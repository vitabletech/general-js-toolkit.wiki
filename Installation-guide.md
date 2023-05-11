
### How General users like HTML or PHP developer use our package
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script src="dist/general-js-toolkit.js"></script>
</head>
<body>
    <h1>testing</h1>
    <script>
        console.log(generalJs.add(1, 2)); // 3
        console.log(generalJs.checkIsEmpty('')); // true
        console.log(generalJs.invalidNumber('not a number')); // true
      </script>
</body>
</html>
```
### How react developer  use it
```
npm i general-js-toolkit
import { add, checkIsEmpty, invalidNumber } from 'general-js-toolkit';
console.log(add(2, 5));
console.log(checkIsEmpty('checkIsEmpty'));
console.log(invalidNumber(45));
```