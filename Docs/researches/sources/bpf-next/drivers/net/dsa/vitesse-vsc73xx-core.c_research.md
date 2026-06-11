# Research: sources/bpf-next/drivers/net/dsa/vitesse-vsc73xx-core.c

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/vitesse-vsc73xx-core.c`
- Purpose: transport-independent DSA core for Vitesse VSC7385/7388/7395/7398. It defines register/block layout, performs chip detection/reset/setup, exposes MDIO-over-switch access, manages VLAN/FDB/STP/bridge behavior, provides ethtool stats, and registers GPIO lines.
- Important symbols/configuration: large sets of `VSC73XX_*` register/bit macros define the MMIO/SPI ABI; `vsc73xx_detect`, `vsc73xx_setup`, `vsc73xx_init_port`, `vsc73xx_reset_port`, VLAN helpers (`vsc73xx_vlan_commit_*`), FDB helpers (`vsc73xx_fdb_*`), phylink callbacks, `vsc73xx_ds_ops`, and GPIO callbacks are the main control path.
- Dependencies/integration: relies on bus-specific `vsc73xx_ops->read/write`, DSA core, phylink, OF, tag_8021q, internal MDIO, GPIO, and mutex-protected FDB walks. `vsc73xx_probe()` is the common entry used by both platform and SPI wrappers.
- Risks: one visible setup loop writes reset to MAC subblock `4` on every iteration instead of using loop variable `i`, which looks like a real port-reset bug. VLAN behavior is hardware-constrained: per port it only supports “none/one/all untagged.” FDB entries use 4-bucket hashing, so static insertion can overflow.
- Study notes: the file mixes hardware ABI definitions and driver policy. The tag_8021q integration is central: standalone/VLAN-unaware operation is emulated through reserved VLANs and port-based defaults rather than a proprietary DSA tag.
