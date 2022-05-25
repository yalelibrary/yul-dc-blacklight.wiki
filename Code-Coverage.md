We maintain high quality automated software tests, and we use test driven development. 

We measure our test coverage so we can find places in our code where it is insufficiently tested. We measure test coverage with simplecov, but we recognize that a code coverage number is insufficient for high quality software tests. We aim for 97% and if a pull request drops coverage more than 3% then it should not be converted into ready for review until code coverage or sufficient spec quality is assured.

Our code coverage metrics can be found here: [yul-dc-blacklight](https://app.circleci.com/pipelines/github/yalelibrary/yul-dc-blacklight) & [yul-dc-management](https://app.circleci.com/pipelines/github/yalelibrary/yul-dc-management)

Visit any coverage step to see the pull request's code coverage percentage.  A visual output can be found in the Artifacts tab of a coverage job at `home/app/webapp/coverage/index.html` that will detail coverage by file.

![image](https://user-images.githubusercontent.com/36549923/170329868-4594eeda-0fad-4334-9684-d48f0f8900b8.png)
![image](https://user-images.githubusercontent.com/36549923/170330087-b83a4c4c-ca9a-45ea-b9b6-36da72e58d43.png)


For more background, read this [article by Martin Fowler about measuring test coverage](https://www.martinfowler.com/bliki/TestCoverage.html). 