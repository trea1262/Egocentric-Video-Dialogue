# Egocentric-Video-Dialogue
We design a new dataset, EgoDialogue, which contains two main subsets: a closed-set subset and an open-ended subset.
The close-set subset comprises 1,844 samples in total, with 1,296 samples in the training set (321 direct and 975 indirect), 274 samples in the validation set (64 direct and 210 indirect), and 274 samples in the test set (72 direct and 202 indirect).
The open-ended subset comprises 1,248 samples in total, with 998 samples in the training set (441 indoor and 557 outdoor), 125 samples in the validation set (60 indoor and 65 outdoor), and 125 samples in the test set (55 indoor and 70 outdoor).

### 🖼️ Closed-set Examples

Example 1

dialogue
Q1: What is the last action the person did in the video?<br>
A1: Put spoon to the other person<br>
Q2: Which object changed its status when the other person put spoon to the other person in the video?<br>
A2: Closet (ground-truth)

video:

<video src="samples/30k-21-3-2|P2|1920|2401.mp4" width="300" controls></video>

Example 2

dialogue
Q1: What is the first action the person did in the video?<br>
A1: Open juicer<br>
Q2: Did the attribute of knife changed because of open juicer?<br>
A2: No<br>
Q3: Is knife visible to the other person after the person get something from something?<br>
A3: No<br>
Q4: what will the person do next after this video?<br>
A4: Put cutting-board to the other person (ground-truth)

video:

<video src="samples/28k-22-2-2|P2|0|428.mp4" width="300" controls></video>

### 🎬 Open-set Examples

Example 3

dialogue

Q1: What is the model of the 3D printer?  <br>
A1: Original prusa i3 mk3 <br>
Q2: Where can I find the warning symbols on that?<br>
A2: On the black part of fuselage<br>
Q3: How do I turn it on?<br>
A4: Press the power button on the front panel (ground-truth)

video:

<video src="samples/d9ab7264-d896-4d90-9d41-bec9004626f9.mp4" width="300" controls></video>

Example 4

dialogue
Q1: What is the first action the person did in the video?<br>
A1: Open juicer<br>
Q2: Did the attribute of knife changed because of open juicer?<br>
A2: No<br>
Q3: Is knife visible to the other person after the person get something from something?<br>
A3: No<br>
Q4: what will the person do next after this video?<br>
A4: Put cutting-board to the other person (ground-truth)

video:

<video src="samples/e1bedcde-2e8e-4a49-a0c5-4353cddc90b8.mp4" width="300" controls></video>
