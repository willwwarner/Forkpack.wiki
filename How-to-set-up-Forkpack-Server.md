# Setting up Forkpack Server (2.0)
1. Download your desired version of [Forkpack Server](https://modrinth.com/modpack/forkpack-server/)
2. [Set up a NeoForge server](https://docs.neoforged.net/user/docs/server) that is the same version of Minecraft as the Forkpack you downloaded
3. Make sure the server runs correctly before proceeding
4. Rename the `Forkpack Server.mrpack` that you downloaded to a `.zip` file, and extract the `.zip`
5. Open the newly extracted folder and then `overrides` inside it
6. Copy all the mods (`.jar`) in `includedmods` to the `mods` folder in your server
7. Copy all the datapacks (`.zip`) in `includeddatapacks` to the `datapacks` folder in your server

# Setting up Forkpack Server (1.0)
1. Download your desired version of [Forkpack Server](https://modrinth.com/modpack/forkpack-server/)
2. Set up a fabric server that is the same version of Minecraft as the Forkpack you downloaded ([windows](https://wiki.fabricmc.net/player:tutorials:server:windows) / [linux](https://wiki.fabricmc.net/player:tutorials:install_server))
3. Rename the `Forkpack Server.mrpack` to a `.zip` file, and extract the `.zip`
4. Open the newly extracted folder and then `overrides/includedmods` inside it
5. Copy all the mods (`.jar`) in `includedmods` to the `mods` folder in your server
6. You're done, you may need to restart the server to get the mods to run