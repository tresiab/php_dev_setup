Example workflow for a new project
==================================

# 1. Create new project
mkdir ~/projects/my-php-test
cd ~/projects/my-php-test

# 2. Symlink dev_setup
ln -s ~/dev_setup dev_env

# 3. Copy environment file
cp dev_env/.env.example .env
vi .env     # update environment variables

# 4. Copy Makefile
cp dev_env/Makefile.example Makefile

# 4. Create composer.json
cp dev_env/composer.json.example composer.json
# or composer init

# 5. Copy php-cs-fixer
cp dev/.php-cs-fixer.php.example .php-cs-fixer.php

# 6. Start Docker
make up

# 7. Install dependencies inside container
docker compose exec php composer install

# 8. To stop container
make down

# 9. To clean volumes
make clean-volumes

# 10. To clean images
make clean-images
