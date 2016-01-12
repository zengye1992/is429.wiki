<html ng-app="sampleApp">
  <head>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.0-beta.17/angular.min.js"></script>
    <script src="https://cdn.firebase.com/js/client/1.0.18/firebase.js"></script>
    <script src="https://cdn.firebase.com/js/simple-login/1.6.3/firebase-simple-login.js"></script>
    <script src="https://cdn.firebase.com/libs/angularfire/0.8.0/angularfire.min.js"></script>
  </head>
  <body>
   
   
    <h3>Why do we need security?</h3>
    
    <div ng-controller="msgCtrl">
    <ul>
      <li ng-repeat="message in messages">
        <!-- exit a message -->
        <input ng-model="message.text" ng-change="messages.$save(message)" />
        <!-- delete message -->
        <button ng-click="messages.$remove(message)">X</button>
      </li>
    </ul>
    <!-- push a new message into the array -->
    <form ng-submit="addMessage(newMessageText)">
      <input ng-model="newMessageText" />
      <button type="submit">add message</button>
    </form>
  </div>
  <script>
      var app = angular.module("sampleApp", ["firebase"]);
      
      app.controller("msgCtrl", function($scope, $firebase) {
        var ref = new Firebase("https://week2sfsdg.firebaseio.com");
        var sync = $firebase(ref);
        $scope.messages = sync.$asArray();
        $scope.addMessage = function(text) {
          $scope.messages.$add({text: text});
        }
      });
  </script>
    
  </body>
</html>