# Binary Threshold  
if src(x,y) > thresh  
  dst(x,y) = maxValue  
else  
  dst(x,y) = 0   
 
# Inverse Binary Threshold  
if src(x,y) > thresh  
  dst(x,y) = 0  
else  
  dst(x,y) = maxValue 

# Truncate Threshold
if src(x,y) > thresh
  dst(x,y) = thresh
else
  dst(x,y) = src(x,y)

# Threshold to Zero
if src(x,y) > thresh
  dst(x,y) = src(x,y)
else
  dst(x,y) = 0

# Inverted Threshold to Zero
if src(x,y) > thresh
  dst(x,y) = 0
else
  dst(x,y) = src(x,y) 
