# creatures

## Rivalform for Windows

[Download Rivalform.exe](release/Rivalform.exe?raw=true). Run the game and use **Update** to check this repository for a signed Windows release.

Open **Multiplayer** and choose **Start new multiplayer creature tournament** to host on your Windows PC. Choose two or three farms. Each farm starts with three creatures generated and drawn afresh for that tournament. Resuming restores the same creatures. The first farm to seven match wins takes the tournament. Arena deaths last for the entire tournament.

Multiplayer runs in the main game window. Choose **Rename creature** in your farm panel to name a founder or offspring there. The name is visible to the other farmers and is saved with your tournament. **Save & leave** returns the host to the multiplayer lobby, where **Return to arena** restores the solo game.

Two farmers compete per match. Three-player games rotate the competing pair and the third farmer can watch. Only the third match is a simultaneous 2v2. Each competing farmer selects two different living creatures for that match.

After each match, all farms get one breed for the break and the winner gets a second. Walk home to breed. The two competing farmers then walk to opposite arena entrances and ready up. The first match starts with zero breeds.

### Friends playing from other homes

The host runs the game and server. Use **Open internet route**, allow the game through Windows Firewall if prompted, then **Copy invite** and send it privately to your friends. Friends paste the invite into **Multiplayer → Join tournament**. If automatic mapping is unavailable, forward TCP port 48761 to the host PC and enter the router’s public address before copying the invite. A shared private VPN also works when the router is behind carrier-grade NAT. Close the tournament to stop hosting.

Friends can start with a copy of the same Windows executable. If a guest lacks direct repository access, the updater can retrieve the same signed release from the running host using the tournament invite. The game checks its signed manifest, SHA-256, size and Windows version before installing.
