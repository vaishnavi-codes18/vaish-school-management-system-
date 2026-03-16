Installation

Clone the repository

git clone https://github.com/your-username/school-management-system.git

Open the project folder

cd school-management-system

Install dependencies

composer install

Copy environment file

cp .env.example .env

Generate application key

php artisan key:generate

Run database migrations

php artisan migrate

Start the server

php artisan serve
