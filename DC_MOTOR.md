/*****************************
  DC MOTOR CONTORLLER
 ****************************/
int MOTOR1_A = 12;
int MOTOR1_B = 13; 

void setup() 
{ 
    pinMode(MOTOR1_A, OUTPUT);
    pinMode(MOTOR1_B, OUTPUT);     
}

void loop() 
{
    forward();
    delay(3000);
    motor_stop();
    delay(3000); 
    backward();
    delay(3000);
    motor_stop();
    delay(3000); 
}

void forward()
{
    digitalWrite(MOTOR1_A,HIGH); 
    digitalWrite(MOTOR1_B,LOW); 
}

void backward()
{
    digitalWrite(MOTOR1_A,LOW);
    digitalWrite(MOTOR1_B,HIGH);
}

void motor_stop()
{
    digitalWrite(MOTOR1_A,HIGH); 
    digitalWrite(MOTOR1_B,HIGH); 
}