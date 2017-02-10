Summary of meetings

**4.11.2016**  
Environment installation, proposal report writing.
We focused in how to install and use TensorFlow in Linux and Windows. Anaconda 2 (Python 2.7) is used in Linux and Anaconda 3 (Python 3.5) is used in Windows.  
We also start to write proposal report.  

**11.11.2016**  
UML, prototype code, proposal report writing.  
Continue with the proposal report. We added simple UML diagram.  
We started to work on the initial code.  

**18.11.2016**  
Environment installation, Prototype code, TensorFlow learning, proposal report writing.  
As part of the project, we have to learn TensorFlow. [TensorFlow](https://www.tensorflow.org/) is similar to [Theano](http://deeplearning.net/software/theano/)

**20.11.2016**  
Instruction meeting for data set and environment tools.  
We were guided by our instructor Asaf about the dataset (CT scans) and how to open it.  
There are volumes (the CT scans, out 'input' for the neural network [X]) and there are segmentations (the marks of the organs, the expected 'output' [Y]).  
It is obvious now what the network need to learn.  
Suppose Y' is network output, we need to train the network until |Y-Y'| < epsilon, where epsilon was defined in prototype report as 0.1 . It means we want to acheive accuracy of at least 0.9 .  

**25.11.2016**  
Data preparation function implementation.    
We start to implement data preparation function, which means we load CT scans and segmentations, crop the relevant part of the scans (where liver and kidneys are exists), cut the scans to patches (14x14 pixels) and normalize the data.  

**30.11.2016**  
Data preparation function implementation.  
Continue the same function implemntation from last meeting.  

**11.12.2016**  
TensorFlow session implementation.  
Learning algorithm implementation using TensorFlow, TensorFlow learning.  
We implemented TensorFlow session, which is where the initialization of everything occures.  
The session is the part after we prepare the data for the neural network. It performs the initialization of the variables, placeholders and the neural network itself and then performs the training process.  

**13.12.2016**  
Learning algorithm implementation using TensorFlow, TensorFlow learning.
We implement the training process and check it for one iteration (just to check the code). It passed!

**16.12.2016**  
Learning algorithm implementation using TensorFlow, TensorFlow learning.
Unfortunately, the computer we are running the training process is not strong enough.  
Trying to run the training process for more then one iteration caused the computer to freeze.  
We are searching for solution.  
We also need to save data on harddrive instead of on RAM (we init astronomic variables which saves the loaded data).

**20.12.2016**  
Simple network implementation using TensorFlow.

**23.12.2016**  
Double network implementation using TensorFlow.
Triple network implementation using TensorFlow.

**30.12.2016**  
Learning and analyze CT dataset.
Understand CT structure.
Understand how to extract features from CT image.
convert CT dataset to matrix of features.  

**6.1.2017**  
AWS instance, TensorFlow learning.
We found a solution for our problem since 16.12.2016 meeting. We are going to use [p2.xlarge AWS instance](https://aws.amazon.com/ec2/instance-types/p2/), which have one NVIDIA K80 GPU.  

**13.1.2017**  
Prototype report, prototype video, data preparation function characterization.

**27.1.2017**  
data preparation function characterization and implementation.

**7.2.2017**  
Summaries meeting content.