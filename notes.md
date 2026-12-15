# Project Notes

## November 4th, 2026

- Plan the project and create the research question
- Find a dataset to use for the project
Question: How does Spotify's AI DJ (DJ X) impact overall reviews of the streaming service on the Google Play Store?
Dataset Link: https://www.kaggle.com/datasets/ashishkumarak/spotify-reviews-playstore-daily-update

- The dataset has a usability rank of 10.00 on Kaggle, but I am going to check the data types, values, etc
1. Created the dataframe
2. Checked the data types for each column and checked for null values
   - Didn't get rid of the null values in the "reviewCreatedVersion" column because the version of the app and the date the review was written align with one another
3. Deleted the "thumbsUpCount" column because it's not needed for the analysis, and the "appVersion" column because it contains the same information as the "reviewCreatedVersion" column
4. Double checked the range of dates and the rating counts to make sure they matched the information given on Kaggle

- Starting the analysis
1. Loaded the clean dataset
2. Scanned the "content" column for rows containing the string "DJ" (both uppercase and lowercase)
3. Read the reviews and noticed some reviews don't correlate with DJ X feature (part of the noise in the data)
4. Found the count for each rating based on the selection of reviews containing the keyword
5. Created a bar chart to visualize the counts
   - 1 star and 5 star ratings have the highest counts, meaning afterthoughts regarding the function are mixed

## November 5th, 2026

- Obtain reviews prior to the release of DJ X and compare to the reviews after the function's release
1. Create a separate dataframe of all reviews prior to the release of DJ X
2. Calculate the means for each set of reviews
   - Mean rating after DJ X release: 3.1146 (567 reviews containing the "DJ" keyword)
   - Mean rating before DJ X release: 2.5046 (39,666 reviews; all reviews prior to DJ X release)

First potential conclusion: The release of the DJ X function aided in increasing the rating of the Spotify app overall.
Next steps: Use a statistical distribution to help confirm these results, or to find some missing considerations that are not obvious as of now.

## November 6th, 2026

- Apply statistical distribution to the data to validate previous results
1. Decision: I am going to use Welch's t-test because the aim of this statistical test is to determine whether the difference between the two independent groups' means with different variances is statistically significant.
2. H0: µa = µb; a represents the set of reviews prior to the release of DJ X, b represents the set of reviews after the release of DJ X containing the keyword "DJ"
3. H1: µa ≠ µb
4. α = .05
5. Variance of a: 2.1042
6. Variance of b: 2.3773
7. T-statistic value of -9.3627 -> µa < µb
8. P-value of 1.6908e-19 < .05 -> the difference in mean ratings is statistically significant
9. Cohen's D effect size: .3957 to .4206 (range of dividing the difference of the means over the standard deviation for each group) -> the statistically significant difference in mean ratings is small to medium

Next steps: Determine whether or not its the DJ X function that specifically effected Spotify's ratings in this particular manner. MAYBE look into reviews after the release of DJ X that don't directly comment about it.

## November 7th, 2026

- Changing focus to look into the specific language used in reviews that communicate satisfaction/dissatisfaction with DJ X function (uppercase words)
- Prediction: Dissatisfied reviews will have a higher likelihood of containing fully uppercase words
1. Grouping reviews into two categories: 305 dissatisfied (1-3 score, including 3 because mixed reviews still include a good level of negatives regarding something) and 262 satisfied (4-5 score, reviews that have little to no dissatisfaction)
2. Creating a function that finds all reviews that contain at least one word that is 3 characters or more and is all uppercase (some error with "I'm" for instance)
3. Applying the function to both groups
4. Calculating percentage of ratings containing uppercase words in both groups -> 26.89% in dissatisfied, 27.86% in satisfied
5. Explored if the minimum character limit was 4 characters instead of 3 -> 16.39% in dissatisfied, 10.69% in satisfied

Conclusion: Depending on how much noise is contained in each test, the percent difference in uppercase words in reviews was not as large as I initially expected. This could be due to the fact that uppercase words can both express feelings of dissapointment or anger, to excitement.

## November 8th, 2026

- Detect emoji usage in reviews
1. Creating a function that detects whether or not a review contains at least one emoji
2. Applying the function to both groups
3. Percentage of ratings containing emojis: 8.20% in dissatisfied, 15.27% in satisfied
4. Finding the frequency of emojis in each group: 😒 and 🙄 3 times in dissatisfied, ❤️ 8 times in satisfied

- Next step: examining words commonly utilized in the reviews that are satisfied/dissatisfied with the DJ function
1. Creating a function that cleans a string by making the whole thing lowercase, removing punctuation, creating an empty string that will contain each word individually, and adding those words in accordingly
2. Applying the function to both groups and analyzing value counts
3. Noticing words that are insignificant to this test -> removing them from the value counts ("dj", "app", "songs", "music", "spotify", "song", "ai")

## November 10th, 2026

- Analyze dates at which reviews changed when it comes to the release of DJ X
1. Convert data type of "at" column to datetime
2. Group review counts by month, quarter, and year; notice a big jump in reviews from 2K in 2023 Q3 to 11K 2023 Q4
3. Check the same thing for the dataframe containing all reviews with mention of DJ X

## November 11th, 2026

- Looking at the average rating given per month, quarter, or year (depending on what is the best option)
- Prediction: I believe we will see an immediate rise in the average rating a month or two following the release of DJ X.
1. Creating a scatterplot visualization to understand how mean score rating changes each quarter; some decreases after the DJ X release (why?)

## November 16th, 2026
- Revisiting the scatter plot
1. I'm surprised to see that the mean rating after the release of DJ X decreased despite earlier tests examining the mean rating after the release of DJ X with reviews containing the keyword "DJ". My guess is this could be due to the fact that there are unseen factors that could be swaying the mean rating more than the AI DJ function.
- Final Step: read some newer reviews to get a sense of some other potential factors that could be affecting ratings.
1. Complaints: premium subscription/money grab, negative experience connecting Spotify to Internet, application bugs
- ANALYSIS COMPLETE
- Next Step: Create a report

## November 17th, 2026
- Begin report (starting abstract and introduction)

## November 18th, 2026
- Continue report (finish introduction and data preparation, start analysis)

## November 22nd, 2026
- Continue report (continue analysis)

## November 29th, 2026
- Continue report (statistical distribution)

## November 30th, 2026
- Continue report (NLP; uppercase words)

## December 14th, 2026
- Finish report
