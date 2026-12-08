# KygekPingTPS

[![Build](https://github.com/thebigcrafter/KygekPingTPS/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/thebigcrafter/KygekPingTPS/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/thebigcrafter/KygekPingTPS)](https://github.com/thebigcrafter/KygekPingTPS/releases)
[![Downloads](https://img.shields.io/github/downloads/thebigcrafter/KygekPingTPS/total)](https://github.com/thebigcrafter/KygekPingTPS/releases)
[![License](https://img.shields.io/github/license/thebigcrafter/KygekPingTPS)](LICENSE)
[![Discord](https://img.shields.io/discord/1087729577004122112?label=Discord&color=5865F2&logo=discord)](https://discord.gg/PykBfE2TZ9)

> [!IMPORTANT]
> Since version `2.0.4`, thebigcrafter's KygekPingTPS plugin is tailored mainly to work with the [Axolotl-PM](https://github.com/axolotl-pm/PocketMine-MP) server software. Plugin support on other post-PMMP forks are not guaranteed nor endorsed by thebigcrafter; if you would like to expand support into other post-PMMP forks, consider forking the [*`PM5-PMMP`*](https://github.com/thebigcrafter/KygekPingTPS/tree/pm5-pmmp) branch (which will bring you back to the original PMMP 5 version) into a new repository.

## Requirements

- PHP 8.4.
- Axolotl-PM API 5.0.0 minimum, with compatibility checked through PocketMine-MP release 5.52.0.
- [Hydrogen](https://github.com/thebigcrafter/Hydrogen) is used for the update-check and configuration-maintenance helpers declared by the Poggit manifest.

# 📖 About

A plugin for Axolotl-PM (PocketMine-MP API 5) to check the server TPS and player ping. It provides commands for checking the server TPS and the network latency of yourself or another online player.

# 🧩 Features

- Check server TPS using command
- Check your network ping using command
- Check other players' network ping using command
- Works in console
- Invalid player name detection
- Customizable command messages
- Automatic plugin updates checker
- Commands messages instantly updated after change

# ⬇️ Installation

1. Download the latest plugin PHAR from [GitHub Releases](https://github.com/thebigcrafter/KygekPingTPS/releases). Use an older release only when investigating a compatibility issue.
2. Put `KygekPingTPS.phar` in the `plugins` folder.
3. Restart Axolotl-PM.
4. Done!

# 📜 Commands & Permissions

| Command          | Description              | Permission           | Default |
| ---------------- | ------------------------- | ------------------- | ------- |
| `/ping [player]` | Current ping of a player  | `kygekpingtps.ping` | true    |
| `/tps`           | Current TPS of the server | `kygekpingtps.tps`  | true    |

💡 Tips:
- Use `-kygekpingtps.ping` to blacklist the `/ping` command permission.
- Use `-kygekpingtps.tps` to blacklist the `/tps` command permission in PurePerms.

# ⚙️ Configuration

After the first start, edit `plugin_data/KygekPingTPS/config.yml` to customize the prefix and messages. The placeholders `{prefix}`, `{player}`, `{ping}` and `{tps}` are supported by the corresponding message fields, and `&` can be used for formatting codes. Leave a message empty to use the built-in default. Keep `config-version` unchanged; the plugin uses it for configuration migration.

# 🚢 Other Versions

- [Nukkit](https://github.com/KygekTeam/KygekPingTPS-Nukkit)
- [SpigotMC/PaperMC](https://github.com/KygekTeam/KygekPingTPS-Spigot)

# ⚖️ License

Licensed under the [GNU General Public License v3.0](https://github.com/thebigcrafter/KygekPingTPS/blob/main/LICENSE) license.

# 🛠️ Development

Install the locked development dependencies and run the maximum-level analysis before submitting changes:

```shell
composer install
composer run analyse
```

The checked-in Poggit manifest remains the source of the plugin dependency declaration. [DevTools](https://github.com/AxolotlBucketLabs/DevTools) is used by the packaging environment to assemble and validate the plugin; this README describes that function without copying a builder revision.
