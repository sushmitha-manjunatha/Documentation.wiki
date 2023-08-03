# Table of Contents
1. [Device Discovery](#device-discovery)
2. [My topic subtitle](#my-topic-subtitle)
3. [My topic subtitle](#my-topic-subtitle)



# Device Discovery
## Introduction 
Device Discovery is a process of locating any device or interface connected in a network. This process provides detailed hardware and software information and helps an administrator/user to manage all the devices in the network. To discover a device, it has to be first added to the network.

## Requirements
* Device IP Address and DNS name
* Technology (IPMPLS/NGE/CVPN)
* Device Group list where the device is to be added
* All the interfaces that have to be added
* System and Interface level Metrics

## Adding a New Device

### Configuring a Discovery Profile
The process of Auto Discovery requires adding of a new device as given below: 
1. Go to the **Administration** tab found on the left top corner of the screen.
1. In the navigation pane present on the left, click on **Manage Disco Profiles** found under **Discovery Actions** label to display a list of profiles as shown in the screenshot below. 
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/7394108e-3407-473c-ac27-cf70d764e3a0)
1. A device can be added under any category based on requirements. Select a required profile from the list (example highlighted in the screenshot above: **IP MPLS new device**).
1. Click on **Modify** icon to display the Manage Discovery Profiles window as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/63a7e2ed-8442-4d90-b8db-35865af76a38)
1. Add IP Addresses of new devices in the **Seed List** box.
1. Click on **Submit** button to navigate to **Broker Scheduled Jobs** window as shown in the screenshot below. This confirms that the new devices have been added and that the configuration of the discovery profile has been completed. 
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/570ff856-e265-4468-96a0-3d04ca9cb412)

### Running Auto Discovery

Once the new devices have been added, they need to be located in the network by performing **Auto Discovery** as given below.
1. Go to **Administration** tab found on the left top corner of the screen.
1. In the navigation pane present on the left, click on **Broker Control** found under **Admin Modes** label.
1. Select the required collection server i.e. **Scheduled Jobs** found under **Brokers** label.
1. Select **Device Auto Discovery** from **Broker Scheduled Jobs** window.
1. Click on the **Run** button (with ►sign) found on the left top corner to complete the **Auto Discovery** process.

## SNMP Discovery

### Checking and Listing Device IDs
Each device is associated with a Device ID. This Device ID is paired with a Zone ID  to perform SNMP Device Discovery. The Device IDs for all discovered devices can be located as given below:
1. Go to **Metrics** tab found at the top of the screen.
1. In the navigation pane present on the left, select **Device Monitoring** under **Metric Modes** label as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/962c4715-fe83-4edb-91f0-90fde87c3096)
1. Click on **Groups** tab found under **Device Navigation** label to display devices by groups. The newly added devices do not fall under any of these groups. Instead they get populated after the list of groups (example: **bg-me01-icr01**).
1. Hover the mouse on a newly added device that is listed after the groups. 
The Device ID for this device gets displayed at the left bottom corner of the screen as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/1f7491db-1b60-4c15-8fa6-185984a8fbe3)
1. Similarly, note all the Devices IDs for all the other newly added devices to perform SNMP Discovery.

### SNMP Device Discovery
To perform SNMP Device Discovery, follow the instructions given below:
1. Go to **Administration** tab found on the left top corner of the screen.
1. In the navigation pane present on the left, click on **Broker Control** found under **Admin Modes** label.
1. Select the required collection server i.e. **Scheduled Jobs** found under **Brokers** label as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/830dce94-e83d-4f5b-ad87-0d04af4e5c2b)

1. Select **Device SNMP Discovery** and click on the **Modify** icon  to display **Modify a Scheduled Job** window as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/a1ecb5d0-1a28-4a83-8f84-eba4da7f29bf)
1. In the **Job Arguments** text box, add the Device IDs and Zone ID that were noted earlier and click on **Submit** button as shown in the screenshot above.
1. To check if the SNMP Discovery has been completed successfully, follow the steps given below:
1. 1. Go to **Device Catalog** found under **Admin Modes** label present in the navigation pane on the left, as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/36087699-a62f-4f6d-ad74-1646aa277b85)

   1. Click on any one of the newly added devices listed in the **Groups** tab of navigation pane. If SNMP profile information, device name, IP address, etc. have been populated then the device has been discovered properly.

Following is a screenshot showing information before the device is discovered:
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/da133831-696b-42dc-8c8c-5f4bf17c7c06)

Following is a screenshot showing information after the device is discovered:
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/b614bded-48d1-4ce3-be25-bb40d625790c)

### SNMP Interface Discovery
To perform SNMP Interface Discovery, follow the instructions given below:

1. Go to **Administration** tab found on the left top corner of the screen.
1. In the navigation pane present on the left, click on **Broker Control** found under **Admin Modes** label.
1. Select the required collection server i.e. **Scheduled Jobs** found under **Brokers** label as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/9d4c9309-096f-49fa-a645-6b0734553d5b)

1. Select **SNMP Network Interface Discovery** and click on the **Modify** icon  to display **Broker Scheduled Jobs** window as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/70d80a38-98c6-4357-9458-3cae32a94adb)

1. In the **Job Arguments** text box, add the Device ID, Zone ID that were noted earlier as shown in the screenshot above.
1. Select **Component Name** by using the drop down menu and click on **Submit** button as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/7667c8aa-ea8d-4595-bfe5-754a2d02b2b0)

1. To check if the components have been added successfully, follow the steps given below:
   1. Go to **Metrics** tab found on the left top corner of the screen.
   1. In the navigation pane present on the left, click on **Configuration Admin** found under **Metric Modes** label.
   1. Click on **Manage Polling** found under **Metric Actions** label present in the navigation pane on the left. This window displays all the devices as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/90a90f26-50c8-4480-83fb-80ac01dcc972)

1. Locate all newly added devices by typing in the Search box and click on **Add>>** button as shown in the screenshot below.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/ef0fac0e-4728-46f7-baee-1ff5d4ca2361)

1. The added devices appear in the **Selected Device(s)** box present on the right. After all devices have been added, click on **Submit** button to display the following window:
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/a330664d-7dac-47f1-9546-6bb70eeab6e9)

1. Select values for **Method**, **Poller Template**, and **Threshold Group** by using the drop down menu. Provide **Poll Time** of the devices. Also select the required instances from the list of all the **Available Instance(s)** that pertain to the devices and click on **Add>>** button.
1. The addition of devices and their respective instances completes the **SNMP Interface Discovery**. 

## Device Group Assignment
### Location Based Assignment
To assign devices based on location, follow the instructions given below:
1. Go to **Administration** tab found on the left top corner of the screen.
1. In the navigation pane present on the left, click on **Device Catalog** found under **Admin Modes** label.
1. Select **Manage Device Groups** from **Device Catalog Actions** label. This redirects to a window that populates a list of groups as shown in the screenshot below. Based on the requirements a new device can be added to any category.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/00f2e886-e808-4a5e-ac2b-e06d0c1d4187)

1. Select a group under any location to which the device has to be added and click on the **Modify** icon . This redirects to the following window:
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/f3236da3-7409-45f4-8f16-ff1e79223ec3)

1. Select a device from **Available Device(s)** list and click on **Add>>** button. All the newly added devices get displayed in the **Selected Device(s)** box to the right.
1. Click on **Submit** button to add the device to the selected location.

### CPU Based Assignment
To assign devices based on CPU, follow the instructions given below:
1. Go to **Administration** tab found on the left top corner of the screen.
1. In the navigation pane present on the left, click on **Device Catalog** found under **Admin Modes** label.
1. Select **Manage Device Groups** from **Device Catalog Actions** label. This redirects to a window that populates a list of **High CPU** and **Normal CPU** groups as shown in the screenshot below. Based on the requirements a new device can be added to any category.
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/12ac0fa4-3cc3-4cb2-8185-202c34229fc3)

1. Select a CPU group to which the device has to be added and click on the **Modify** icon. This redirects to the following window:
![image](https://github.com/sushmitha-manjunatha/Documentation/assets/140471672/25ae28f0-caf2-49fd-b58e-1302a438388d)

1. Select a device from **Available Device(s)** list and click on **Add>>** button. All the newly added devices get displayed in the **Selected Device(s)** box to the right.
1. Click on **Submit** button to add the device to the selected CPU group.


[sushmitha291987@gmail.com](mailto:sushmitha291987@gmail.com)





