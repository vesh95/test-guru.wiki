# User

## Attributes
* email
* password_digest

## Relations
### Has many
* user_tests
* * dependent: destroy
* tests
* * through: `user_tests`
* own_test
* * over class `Test`
* * by foreign key `author_id`

## Validations
* email
* * presence

## Methods
### tests_by_level(level)
Returns all `Test` where test level equal `level` param
> method level is model `Test` scope
