```
store = {
  session: {
     user: {
        userData,
    },
 },
  spots: {
      [spotId]: {
        spotData,
      },
    },

   singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData,
      },
    }

 reviews: {
    spot: {
      [reviewId]: {
        reviewData,
       User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
    }
```