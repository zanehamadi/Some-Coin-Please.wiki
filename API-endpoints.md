Relatively simple and clean.

# User endpoints 

### /users - All users (GET)
### /users/:userId - Specific user (GET, DELETE, PUT(?))
### /users/:userId/investments - Specific user investments (GET, POST)
### /users/:userId/following - All products/companies a user is following (GET, POST)

# Investments endpoint
### /investments/:investmentId - Specific investments (GET, PUT)

# Following endpoints
### /following/:followingId - Specific company/product a user is following (GET, DELETE)


# Product Endpoints

### /products - All products (GET, POST)
### /products/:productId - Specific product (GET, PUT, DELETE)
### /products/:productId/updates - All updates from a specific product(GET, POST)

# Update Endpoints
### /updates/:updateId - Specific update (GET, PUT, DELETE)