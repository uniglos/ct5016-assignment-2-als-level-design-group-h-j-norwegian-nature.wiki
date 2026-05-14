The primary adjustments made to the level based on the feedback was only a few minor gameplay adjustments such as fixing the roof clipping bug and adjusting elements like the ammount of avalible ammo. additnally audio will be added to both help immerse the player into the world of the game and guide them through it.

Firstly the lighting of the level was adjusted to make the setting of the level be at night, this is something that was planned at the start of work on the project but was saved until near the end as the final level geometry had not been settled on until this stage of development of the project.

Unlit & Lit Images
<img width="1421" alt="image" src="https://github.com/user-attachments/assets/a56580ab-6f3f-4b3c-bbe1-a98988337cbb" />
<img width="1421" alt="image" src="https://github.com/user-attachments/assets/0d33b1ff-1851-43b1-90cf-1e29fe9489ac" />

<img width="1423" alt="image" src="https://github.com/user-attachments/assets/88fd1dfc-6b4b-404e-9c3b-966dcf2d1b56" />
<img width="1423" alt="image" src="https://github.com/user-attachments/assets/cf977166-d07f-4e93-be4b-aecdb29535cf" />

<img width="1420" alt="image" src="https://github.com/user-attachments/assets/7d1008c3-0b09-4268-b9b3-9348fde3261d" />
<img width="1420" alt="image" src="https://github.com/user-attachments/assets/46625315-c90d-4434-92ed-90bd7c88ecd1" />

<img width="1422" alt="image" src="https://github.com/user-attachments/assets/7d2e68de-af78-4f9a-8512-1d2ce3514d3e" />
<img width="1422" alt="image" src="https://github.com/user-attachments/assets/51e090cd-1644-44ef-82ce-5339cd90e6bb" />

The new enviromental lighting helps tie the overall level together and sets the tone of the level for the player.

After making the lighting adjustments rain effects were added to futher tie the games setting together and to add aditinal immersion to the player experiance.

To add the rain effects a simiple partical effect was created. When designing the rain element care was taken to make sure that the players ability to see wasen't hindered greatly as this could bring down overall enjoyment of the level if it made the game difficult to play.

<img width="1540" alt="image" src="https://github.com/user-attachments/assets/88cec3a6-ed9d-40e1-bdcb-76589e395cbe" />

After implementing rain effect the next element of the game to be added was the opening cutscene that helps to "set the stage" for the player by providing the player with an overview of the level ahead and the final objective location.

To implement the cutscene a CineCamera Object was created and then a level sequence was created where camera movement were plotted out using keyframes to create a simple pan across the level.

Then the cutscene was blueprinted to play when the level was started.

<img width="1430" alt="image" src="https://github.com/user-attachments/assets/7b7b96e3-925b-4981-b051-2f16f483ee12" />

<img width="1069" alt="image" src="https://github.com/user-attachments/assets/767b1710-3909-4409-bd43-94ba1a0f575d" />

Once the cutscene was implemented into the level ambent audio for the level was added in the form of rain sounds, to do this audio was first sourced Royalty free rain audio and added into the project and created, from there simeple blueprinting was done to trigger the audio to play when the level starts which was then tied into the code that starts the cutscene one the start of the level.

<img width="678" alt="image" src="https://github.com/user-attachments/assets/77a0b7dd-2f27-4a08-8655-e3f0fd9fb2fb" />

<img width="1069" alt="image" src="https://github.com/user-attachments/assets/224104c3-6475-416b-9198-e8da642be18c" />

The next task was to add Voice Lines to the game, to do this Dialogue was recorded and added into the game then a reusable Dialogue trigger box was created that would activate one time when the player overlapped with it.

<img width="964" alt="image" src="https://github.com/user-attachments/assets/a1d2d6f4-b2ef-4152-b5e5-e60bda608deb" />

Finally the breakable roof finally became a bespoke asset that works much better that the original version. The new version causes no clipping issues when the player jumps through it fixing the issue reported in the playtest.

