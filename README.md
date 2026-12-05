# vida_taxiApp
مدل سازی تاکسی اینترنتی ساده با متد UML / Simple Modeling of a Ride-Hailing Service Using UML
# سامانه تاکسی اینترنتی \| Ride-Hailing System

**مدل‌سازی با متدولوژی UML \| UML-Based Modeling**

-   **تهیه‌کننده / Prepared by:** ویدا مراقبتی (Vida Meraqebati)
-   **تاریخ گزارش / Report date:** آبان ۱۴۰۵

------------------------------------------------------------------------

# نسخه فارسی

## معرفی پروژه

سامانه تاکسی اینترنتی یک سیستم نرم‌افزاری است که مسافران را از طریق
اپلیکیشن به رانندگان نزدیک متصل می‌کند. مسافر مبدأ و مقصد خود را وارد
می‌کند، کرایه تخمینی را مشاهده می‌کند و درخواست سفر را ثبت می‌کند.

سیستم نزدیک‌ترین راننده آزاد را پیدا کرده و درخواست را برای او ارسال
می‌کند. پس از پذیرش درخواست، راننده به محل مسافر می‌رود، سفر را آغاز می‌کند
و در مقصد به پایان می‌رساند. سپس کرایه نهایی بر اساس مسافت و زمان واقعی
سفر محاسبه و پرداخت می‌شود.

این پروژه با استفاده از نمودارهای UML مدل‌سازی شده و سه قابلیت اصلی آن
عبارت‌اند از:

-   ثبت‌نام مسافر و راننده
-   ثبت و مدیریت درخواست سفر
-   محاسبه و پرداخت کرایه

## اهداف سیستم

-   ثبت‌نام و احراز هویت مسافران و رانندگان با دریافت اطلاعات موردنیاز؛
    برای رانندگان، اطلاعات خودرو نیز ثبت می‌شود.
-   ثبت سریع درخواست سفر و اتصال آن به نزدیک‌ترین راننده آزاد.
-   نمایش کرایه تخمینی پیش از ثبت درخواست، برای کمک به تصمیم‌گیری مسافر.
-   محاسبه شفاف کرایه نهایی بر اساس مسافت، زمان و تعرفه‌های تعریف‌شده.
-   امکان پیگیری وضعیت سفر از زمان ثبت درخواست تا پرداخت کرایه.

## بازیگران سیستم

  -----------------------------------------------------------------------
  بازیگر                              مسئولیت‌ها
  ----------------------------------- -----------------------------------
  مسافر (Passenger)                   ثبت‌نام، ورود، ثبت یا لغو درخواست
                                      سفر، مشاهده کرایه تخمینی، پرداخت
                                      کرایه و امتیازدهی به راننده

  راننده (Driver)                     ثبت‌نام همراه با اطلاعات خودرو،
                                      تغییر وضعیت آنلاین/آفلاین، پذیرش یا
                                      رد درخواست، شروع و پایان سفر

  مدیر (Admin)                        تأیید مدارک رانندگان و تعریف
                                      تعرفه‌های کرایه

  سیستم (System)                      مدیریت جریان درخواست، جستجوی راننده
                                      و انجام محاسبات مربوط به سفر و
                                      کرایه
  -----------------------------------------------------------------------

## امکانات و قابلیت‌ها

### ۱. ثبت‌نام مسافر و راننده

**مسافر:** - ثبت‌نام با نام، شماره تلفن، ایمیل و رمز عبور - ورود به حساب
کاربری - مشاهده و ویرایش پروفایل

**راننده:** - ثبت‌نام با اطلاعات هویتی و شماره گواهینامه - ثبت مشخصات
خودرو شامل پلاک، مدل، رنگ و نوع خودرو - فعال‌شدن حساب پس از تأیید مدارک
توسط مدیر

### ۲. درخواست سفر

-   تعیین مبدأ و مقصد
-   مشاهده کرایه تخمینی و ثبت درخواست سفر
-   جستجوی نزدیک‌ترین راننده آزاد
-   در صورت رد درخواست یا دریافت‌نشدن پاسخ، ارسال درخواست برای راننده
    بعدی
-   امکان لغو درخواست توسط مسافر پیش از شروع سفر
-   نمایش مشخصات راننده و خودرو پس از پذیرش درخواست

### ۳. محاسبه و پرداخت کرایه

-   برآورد کرایه پیش از سفر بر اساس مسافت و زمان تخمینی
-   محاسبه کرایه نهایی پس از پایان سفر بر اساس مسافت و زمان واقعی
-   اعمال حداقل کرایه و ضریب افزایش قیمت در زمان افزایش تقاضا
-   پرداخت کرایه و صدور رسید

### فرمول محاسبه کرایه

``` text
totalAmount = max(
    minimumFare,
    (baseFare
     + pricePerKm * distanceKm
     + pricePerMinute * durationMin)
    * surgeMultiplier
)
```

  متغیر               توضیح
  ------------------- ----------------------------------------
  `minimumFare`       حداقل کرایه
  `baseFare`          کرایه پایه
  `pricePerKm`        مبلغ به ازای هر کیلومتر
  `distanceKm`        مسافت سفر بر حسب کیلومتر
  `pricePerMinute`    مبلغ به ازای هر دقیقه
  `durationMin`       مدت سفر بر حسب دقیقه
  `surgeMultiplier`   ضریب افزایش کرایه در زمان افزایش تقاضا
  `totalAmount`       مبلغ نهایی کرایه

مقادیر تعرفه‌ها، از جمله حداقل کرایه و هزینه هر کیلومتر یا دقیقه، توسط
مدیر سیستم تعیین می‌شوند و در این مدل به‌صورت ثابت در نظر گرفته نشده‌اند.

## مدل‌سازی با UML

در این پروژه از پنج نمودار UML برای نمایش ساختار و رفتار سامانه استفاده
شده است. نمودارها با نرم‌افزار **Rational Rose** طراحی شده‌اند.

### ۱. نمودار Use Case (موارد کاربرد)

این نمودار ارتباط بازیگران با قابلیت‌های سیستم را نمایش می‌دهد.

-   مسافر و راننده امکان ثبت‌نام و ورود به سیستم را دارند.
-   مسافر می‌تواند درخواست سفر ثبت یا لغو کند، کرایه تخمینی را ببیند،
    کرایه را پرداخت کند و به راننده امتیاز بدهد.
-   راننده می‌تواند درخواست را بپذیرد یا رد کند و سفر را آغاز یا تمام
    کند.
-   مدیر مدارک رانندگان را تأیید و تعرفه کرایه را تعریف می‌کند.
-   درخواست سفر شامل ورود به سیستم و تعیین مبدأ و مقصد است (`include`).
-   مشاهده کرایه تخمینی قابلیتی اختیاری در فرایند درخواست سفر است
    (`extend`).
-   پایان سفر و پرداخت کرایه به محاسبه کرایه نهایی وابسته‌اند.

### ۲. نمودار Class (کلاس)

این نمودار کلاس‌های اصلی و ارتباط میان آن‌ها را نشان می‌دهد.

  -----------------------------------------------------------------------
  کلاس                                مسئولیت
  ----------------------------------- -----------------------------------
  `User`                              کلاس پایه و انتزاعی شامل اطلاعات و
                                      عملیات مشترک مسافر و راننده، مانند
                                      ثبت‌نام، ورود و ویرایش پروفایل

  `Passenger`                         درخواست و لغو سفر، پرداخت کرایه و
                                      امتیازدهی

  `Driver`                            پذیرش یا رد درخواست، شروع و پایان
                                      سفر و تعیین وضعیت آنلاین/آفلاین

  `TripRequest`                       نگهداری درخواست ثبت‌شده شامل مبدأ،
                                      مقصد و برآورد کرایه

  `Trip`                              نگهداری اطلاعات سفر واقعی، زمان
                                      شروع و پایان، مسافت و مدت

  `Fare`                              نگهداری پارامترهای تعرفه و محاسبه
                                      مبلغ کرایه

  `Payment`                           ثبت پرداخت کرایه و وضعیت آن

  `Location`                          نگهداری مختصات و اطلاعات مکانی

  `Vehicle`                           نگهداری مشخصات خودروی راننده
  -----------------------------------------------------------------------

روابط مهم: - کلاس‌های `Passenger` و `Driver` از کلاس انتزاعی `User`
ارث‌بری می‌کنند. - هر راننده یک خودرو (`Vehicle`) دارد. - هر مسافر می‌تواند
چند درخواست سفر (`TripRequest`) ایجاد کند. - هر درخواست پذیرفته‌شده به یک
سفر (`Trip`) تبدیل می‌شود. - هر سفر یک کرایه (`Fare`) و حداکثر یک پرداخت
(`Payment`) دارد.

### ۳. نمودار Activity (فعالیت)

این نمودار جریان کلی انجام سفر را در سه مسیر مسافر، سیستم و راننده نمایش
می‌دهد:

1.  مسافر مبدأ و مقصد را وارد می‌کند.
2.  سیستم کرایه تخمینی را محاسبه و نمایش می‌دهد.
3.  مسافر درخواست را تأیید می‌کند.
4.  سیستم رانندگان نزدیک و آزاد را جستجو می‌کند.
5.  اگر راننده درخواست را نپذیرد، سیستم راننده بعدی را بررسی می‌کند.
6.  اگر راننده‌ای در دسترس نباشد، پیام نبود راننده نمایش داده می‌شود.
7.  پس از پذیرش درخواست، راننده به سمت مسافر حرکت می‌کند.
8.  سفر انجام می‌شود و در مقصد پایان می‌یابد.
9.  کرایه نهایی محاسبه و پرداخت می‌شود.

### ۴. نمودار Sequence (توالی)

این نمودار ترتیب تبادل پیام میان اجزای سامانه را در سناریوی اصلی (پذیرش
درخواست توسط راننده) و سناریوی جایگزین (رد درخواست) نمایش می‌دهد.

اجزای اصلی این تعامل عبارت‌اند از: - مسافر - اپلیکیشن - سرور - سرویس
تطبیق راننده - راننده - ماژول محاسبه کرایه - ماژول پرداخت

برآورد کرایه پیش از ثبت درخواست و محاسبه کرایه نهایی پس از پایان سفر، هر
دو توسط ماژول محاسبه کرایه انجام می‌شوند.

### ۵. نمودار State (وضعیت)

این نمودار چرخه عمر یک درخواست و سفر را نمایش می‌دهد:

-   درخواست ثبت می‌شود.
-   سیستم وارد مرحله جستجوی راننده می‌شود.
-   در صورت پذیرش راننده، سفر وارد مرحله حرکت به سمت مسافر و سپس در حال
    سفر می‌شود.
-   پس از رسیدن به مقصد، سفر پایان می‌یابد.
-   کرایه محاسبه‌شده و پرداخت انجام می‌شود.
-   اگر راننده‌ای پیدا نشود، درخواست وارد وضعیت «بدون راننده» می‌شود.
-   پیش از شروع سفر، امکان لغو درخواست وجود دارد.
-   در صورت بروز خطای پرداخت، وضعیت «پرداخت ناموفق» ثبت می‌شود و امکان
    تلاش مجدد وجود دارد.

## ساختار پیشنهادی مخزن

``` text
ride-hailing-system/
├── README.md
└── diagrams/
    ├── use-case.png
    ├── class.png
    ├── activity.png
    ├── sequence.png
    └── state.png
```

برای نمایش تصاویر نمودارها در گیت‌هاب، فایل‌های خروجی نمودارهای Rational
Rose را با نام‌های بالا در پوشه `diagrams` قرار دهید. تا زمانی که این
تصاویر به مخزن اضافه نشده‌اند، بخش‌های توضیحی بالا شرح متنی نمودارها
هستند.

## وضعیت پروژه

این مخزن مستندات تحلیل و مدل‌سازی UML یک سامانه تاکسی اینترنتی را ارائه
می‌کند. این مستند به‌تنهایی به معنی پیاده‌سازی نرم‌افزاری یا آماده‌بودن یک
اپلیکیشن اجرایی نیست.

------------------------------------------------------------------------

# English Version

## Project Overview

The Ride-Hailing System is a software system that connects passengers
with nearby drivers through an application. A passenger enters a pickup
location and destination, views the estimated fare, and submits a ride
request.

The system searches for the nearest available driver and forwards the
request. Once the driver accepts it, the driver picks up the passenger,
starts the ride, and completes it at the destination. The final fare is
then calculated based on the actual distance and duration, and the
passenger pays the fare.

This project models the system using UML diagrams and focuses on three
main capabilities:

-   Passenger and driver registration
-   Ride request management
-   Fare calculation and payment

## System Objectives

-   Register and authenticate passengers and drivers using the required
    information. Driver registration also includes vehicle details.
-   Allow passengers to submit ride requests quickly and match them with
    the nearest available driver.
-   Display an estimated fare before the request is submitted so
    passengers can make an informed decision.
-   Calculate the final fare transparently based on distance, duration,
    and configured pricing rules.
-   Track the ride status from request submission through payment.

## System Actors

  -----------------------------------------------------------------------
  Actor                               Responsibilities
  ----------------------------------- -----------------------------------
  Passenger                           Register, log in, request or cancel
                                      a ride, view the estimated fare,
                                      pay the fare, and rate the driver

  Driver                              Register vehicle information,
                                      switch between online/offline
                                      status, accept or reject requests,
                                      and start or end rides

  Admin                               Verify driver documents and
                                      configure fare rates

  System                              Manage the request workflow, search
                                      for drivers, and process ride and
                                      fare calculations
  -----------------------------------------------------------------------

## System Features

### 1. Passenger and Driver Registration

**Passenger:** - Register with a name, phone number, email address, and
password - Log in to the account - View and edit the profile

**Driver:** - Register with personal information and a driving license
number - Provide vehicle details, including license plate, model, color,
and vehicle type - Account activation after document verification by the
administrator

### 2. Ride Requests

-   Enter pickup and destination locations
-   View the estimated fare and submit a ride request
-   Search for the nearest available driver
-   Forward the request to the next driver if the current driver rejects
    it or does not respond
-   Allow the passenger to cancel the request before the ride starts
-   Display driver and vehicle details after the request is accepted

### 3. Fare Calculation and Payment

-   Estimate the fare before the ride using estimated distance and
    duration
-   Calculate the final fare after the ride using actual distance and
    duration
-   Apply a minimum fare and a surge multiplier when demand increases
-   Process the payment and issue a receipt

### Fare Calculation Formula

``` text
totalAmount = max(
    minimumFare,
    (baseFare
     + pricePerKm * distanceKm
     + pricePerMinute * durationMin)
    * surgeMultiplier
)
```

  Variable            Description
  ------------------- --------------------------------------------
  `minimumFare`       Minimum fare
  `baseFare`          Base fare
  `pricePerKm`        Price per kilometer
  `distanceKm`        Ride distance in kilometers
  `pricePerMinute`    Price per minute
  `durationMin`       Ride duration in minutes
  `surgeMultiplier`   Fare multiplier applied during high demand
  `totalAmount`       Final fare amount

Fare settings, including the minimum fare and per-kilometer or
per-minute rates, are configured by the system administrator. These
values are not hard-coded in this model.

## UML Modeling

This project uses five UML diagrams to describe the structure and
behavior of the system. The diagrams were designed using **Rational
Rose**.

### 1. Use Case Diagram

The Use Case diagram illustrates how system actors interact with the
system's features.

-   Passengers and drivers can register and log in.
-   Passengers can submit or cancel ride requests, view estimated fares,
    pay for rides, and rate drivers.
-   Drivers can accept or reject requests and start or end rides.
-   The administrator verifies driver documents and configures fare
    rates.
-   A ride request includes logging in and specifying pickup and
    destination locations (`include`).
-   Viewing the estimated fare is an optional extension of the ride
    request process (`extend`).
-   Ending a ride and paying for it involve final fare calculation.

### 2. Class Diagram

The Class diagram presents the main system classes and their
relationships.

  -----------------------------------------------------------------------
  Class                               Responsibility
  ----------------------------------- -----------------------------------
  `User`                              Abstract base class containing
                                      shared passenger and driver data
                                      and operations, such as
                                      registration, login, and profile
                                      updates

  `Passenger`                         Requesting and canceling rides,
                                      paying fares, and rating drivers

  `Driver`                            Accepting or rejecting requests,
                                      starting and ending rides, and
                                      managing online/offline status

  `TripRequest`                       Stores a submitted request,
                                      including pickup, destination, and
                                      estimated fare

  `Trip`                              Stores actual ride information,
                                      including start/end times,
                                      distance, and duration

  `Fare`                              Stores fare parameters and
                                      calculates the fare amount

  `Payment`                           Records fare payments and their
                                      status

  `Location`                          Stores coordinates and location
                                      information

  `Vehicle`                           Stores the driver's vehicle details
  -----------------------------------------------------------------------

Key relationships: - `Passenger` and `Driver` inherit from the abstract
`User` class. - Each driver has one `Vehicle`. - A passenger can create
multiple `TripRequest` objects. - Each accepted request is converted
into a `Trip`. - Each trip has one `Fare` and at most one `Payment`.

### 3. Activity Diagram

The Activity diagram describes the overall ride workflow across three
swimlanes: Passenger, System, and Driver.

1.  The passenger enters the pickup and destination locations.
2.  The system calculates and displays the estimated fare.
3.  The passenger confirms the request.
4.  The system searches for nearby available drivers.
5.  If a driver rejects the request, the system checks the next driver.
6.  If no driver is available, the system displays a no-driver
    notification.
7.  After a driver accepts, the driver travels to the passenger.
8.  The ride takes place and ends at the destination.
9.  The final fare is calculated and paid.

### 4. Sequence Diagram

The Sequence diagram shows the order of messages exchanged between
system components in the main scenario (driver accepts the request) and
an alternative scenario (driver rejects the request).

The main participants are: - Passenger - Application - Server - Driver
Matching Service - Driver - Fare Calculation Module - Payment Module

Both the fare estimate before request submission and the final fare
calculation after the ride are handled by the fare calculation module.

### 5. State Diagram

The State diagram represents the lifecycle of a ride request and ride:

-   The request is submitted.
-   The system starts searching for a driver.
-   If a driver accepts, the ride moves to the driver-on-the-way state
    and then to the in-progress state.
-   The ride ends when the destination is reached.
-   The fare is calculated and payment is processed.
-   If no driver is found, the request enters the **No Driver** state.
-   The passenger can cancel the request before the ride starts.
-   If a payment error occurs, the system enters the **Payment Failed**
    state, from which another payment attempt can be made.

## Suggested Repository Structure

``` text
ride-hailing-system/
├── README.md
└── diagrams/
    ├── use-case.png
    ├── class.png
    ├── activity.png
    ├── sequence.png
    └── state.png
```

To display the UML diagrams on GitHub, export the diagrams from Rational
Rose and add the image files to the `diagrams` folder using the
filenames shown above. Until those images are added to the repository,
the sections above provide text descriptions of the diagrams.

## Project Status

This repository contains the analysis and UML modeling documentation for
a ride-hailing system. The documentation does not, by itself, indicate
that the software has been implemented or that an executable application
is available.
