# Code work assignments 02/04/19
Emina - Get the GRIP code developed and onto the Raspberry Pi on the Practice Bot

Liron - Add the Pigeon IMU capability to the bot

http://www.ctr-electronics.com/control-system/gadgeteer-imu-module-pigeon.html#product_tabs_technical_resources

 set up so we can have field-centric drive like we have with the NAVx

There is a Mecanum constructor that uses a gyro input.  We need to provide the gyro reading and add it to the mecanum code. 
Look in the CTRE examples github repo for guidance:

https://github.com/CrossTheRoadElec/Phoenix-Examples-Languages/blob/master/C%2B%2B/PigeonStraight/src/main/cpp/Robot.cpp 