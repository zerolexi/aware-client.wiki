Welcome to the SDP Team 43 wiki!

[[images/uconn wifi measuring.png | height = 250px]]

1. <a href="#what">What is this project?</a>
2. <a href="#important">Why is WiFi monitoring important?</a>
3. <a href="#challenge">Why is Wifi monitoring challenging?</a>
4. <a href="#plan">What is our plan?</a>

<a name="what"/>

## Background: What is this project?

Team 43 has been tasked with creating a privacy-focused and energy-conscious continuous wireless network monitoring solution for the University of Connecticut. Utilizing a smartphone app, end-users, such as students and faculty, will be able to log network statistics across the campus without any manual input. This data is then logged to a monitoring server where network administrators can monitor and maintain the integrity of the campus's WiFi networks.

Since the network status information needs location data for administrators to pin-point the exact position of issues, there becomes a possibility for location data to end up in the wrong hands. This could result in bad actors utilizing unsecured location data to track users and create maps of frequently visited areas. This is why we will implement [[local differential privacy (LDP)|03.-Local-Differential-Privacy]], a technique for obscuring and perturbing data while still allowing for useful statistics to be inferred. This perturbing will be done on the device before data is sent, keeping user's sensitive location data private along every step of the path.

Below is a simple diagram showing the flow of data from the end-user device to the administrator. No raw location data is ever sent from the user’s device.

[[images/LDP border.png]]

<a name="important"/>

## Why is WiFi monitoring important?

In today’s increasingly connected age, the need for reliable wireless networking is higher than ever. At the University of Connecticut, students and faculty require an internet connection to access course materials, assignments, communications, and more. Slow and irregular WiFi can be frustrating, leading to lost productivity and unhappy users. With thousands of access points across hundreds of buildings, maintaining a consistent networking experience is a challenge. Configuration issues, hardware failure, building geometry, and user errors can all contribute to a degradation of the network. Monitoring the health of the network through bandwidth and signal strength measurements can allow network administrators to see which areas and access points are underperforming and need additional troubleshooting. Continuous monitoring can even allow administrators to analyze trends in the data, allowing for proactive maintenance in areas with downward trends.

<a name="challenge"/>

## Why is Wifi monitoring challenging?

With a campus as large as UConn Storrs, it’s infeasible for network administrators to do regular surveys of the network’s health at every possible location. It would be extremely time consuming and expensive for administrators to perform manual site surveys or evaluations. Relying on user reports is also difficult, as someone saying that a website is slow to load could have a multitude of factors, such as the website host or the user’s device, that aren’t related to the WiFi connection. While administrators can rely on software tools to tell them if access points are online or how much load they’re experiencing, this fails to capture the conditions that users and clients connected are actually encountering.

<a name="plan"/>

## What is our plan?

Our plan is to utilize and modify an existing mobile sensing framework for Android devices called AWARE ([[more information in the next section|02.-What-is-AWARE?]]). We can modify AWARE to add additional wireless network information collection and add local differential privacy to its location collection. This will save us the headache of creating an Android app from the ground up, giving us time to focus on our additions. So far, we’ve implemented the additional WiFi data collection and have collected some [[preliminary test data|04.-Preliminary-Testing]]. We also intend to change when and how the app decides to collect data. By primarily collecting data when users are moving, we can save energy and also reduce overreporting of a single location.

