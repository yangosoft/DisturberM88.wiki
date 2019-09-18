```
void disturb1()
{
    uint32_t i = 500;
    int32_t j = 100;
    
    auto now = secondsUptime;
    
    while(1)
    {
        setPinBuzzer(true);
        delayMs(i);
        setPinBuzzer(false);
    
        if(j>0)
        {
                delayMs(j);
                j--;
        }
            
        i++;
        if((secondsUptime - now) > 1)
        {
            now = 0;
            do
            {
                enableSleep();
                now++;
            }while(now < 5);
            now = secondsUptime;
        }
    }
}

void disturb2()
{
    uint32_t i = 500;
    int32_t j = 1000;
    while(1)
    {
        setPinBuzzer(true);
        delayMs(i);
        setPinBuzzer(false);
    
        if(j>0)
        {
                j--;
        }
        delayMs(j);
            
        i++;
    }
}
```