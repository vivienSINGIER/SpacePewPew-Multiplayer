# SpacePewPew-Multiplayer

> An arcade styled space battle multiplayer game

## Introduction

SpacePewPew-Multiplayer is a real-time multiplayer space combat game that brings back the classic arcade experience with modern networked gameplay. Built with C++ and Winsock, this game allows multiple players to engage in intense space battles over a network. Whether you're testing locally or playing with friends across a LAN, prepare for fast-paced dogfights in the depths of space!

## Requirements

- **IDE:** Visual Studio 2019 or later (with C++ development tools)
- **OS:** Windows (required for Winsock)
- **Network:** Local network or localhost for testing

## Getting Started

### Step 1: Clone and Open the Project

1. Clone this repository to your local machine
2. Navigate to the project directory
3. Locate and double-click the `.sln` (Visual Studio Solution) file
4. Visual Studio will open with both the **Server** and **Client** projects loaded

### Step 2: Launch the Server

The server must be running before any clients can connect.

1. In Visual Studio's **Solution Explorer** (usually on the right side), locate the **Server** project
2. Right-click on the **Server** project
3. Select **"Set as Startup Project"** from the context menu
4. The **Server** project name should now appear in **bold**
5. Press `F5` or click the green **"Start"** button to build and run the server
6. A console window will open showing the server is running and listening on port **1888**
7. **Keep this server window running** while you launch clients

### Step 3: Launch the Client(s)

You can launch multiple client instances to simulate multiplayer gameplay.

#### For the First Client:

1. In **Solution Explorer**, right-click on the **Client** project
2. Select **"Set as Startup Project"**
3. Press `F5` or click the green **"Start"** button
4. The client will launch and prompt you to connect
5. Enter the connection details:
   - **Server IP:** `127.0.0.1` (for localhost) or the server's IP address
   - **Port:** `1888`

#### For Additional Clients:

1. Keep the first client running
2. In Visual Studio, go to **Debug → Start Without Debugging** (or press `Ctrl+F5`)
3. A new client instance will launch
4. Repeat this process to launch as many clients as you want to test

**Tip:** You can also right-click the Client project and select **Debug → Start New Instance** to launch multiple clients quickly.

### Step 4: Play!

Once connected, all clients can see each other and engage in space combat. Have fun!

## 🎮 Connection Details

| **Default Port** | 1888 |

## Development

### Technical Details

- **Language:** C++
- **Networking:** Winsock (Windows Sockets API)
- **Protocol:** UDP with custom encapsulation layer
- **Architecture:** Client-Server model

The game uses UDP protocol for fast, low-latency communication between clients and server, making it ideal for real-time action gameplay where speed is more important than guaranteed delivery.


