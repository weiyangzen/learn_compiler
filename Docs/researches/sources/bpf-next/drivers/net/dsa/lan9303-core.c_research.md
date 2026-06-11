# Research: sources/bpf-next/drivers/net/dsa/lan9303-core.c

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lan9303-core.c`
- Purpose: core DSA driver logic for LAN9303/LAN9354-class 3-port switches. It owns reset/probe, regmap access helpers, PHY access abstraction, ALR/FDB management, port state programming, phylink hooks, and DSA switch registration.
- Important symbols:
  - Large register map and bit definitions for system, PMI/MDIO indirection, switch CSR indirection, ALR, VLAN, mirroring, MIB/RMON-like counters.
  - `lan9303_read()` retries I2C arbitration-loss-like `-EAGAIN`; `lan9303_read_wait()` polls busy bits.
  - `lan9303_indirect_phy_ops` exports indirect PHY access over switch PMI registers.
  - ALR cache helpers (`lan9303_alr_cache_find_*`, `lan9303_alr_add_port`, `lan9303_alr_del_port`) maintain software shadowing of static FDB/multicast entries.
  - DSA ops cover setup, stats, bridge/STP/FDB/MDB, VLAN tag protocol, port enable/disable, and phylink capabilities.
- Dependencies/integration:
  - Depends on `struct lan9303`/`struct lan9303_phy_ops` from `<linux/dsa/lan9303.h>`, DSA/phylink APIs, regmap, GPIO reset, VLAN helper calls, and transport-specific `chip->ops`.
  - Exported entry points `lan9303_probe/remove/shutdown` are consumed by I2C and MDIO front-ends.
  - Port 0 is hard-coded as CPU/xMII port; user ports are 1 and 2.
- Risks:
  - Many helper paths ignore intermediate return values (`lan9303_alr_make_entry_raw`, ALR loops, some bridge/tagging writes), so hardware programming failures can be silent.
  - ALR cache is software-maintained and only tracks static entries added through this driver; divergence from hardware is possible if firmware/EEPROM programs entries externally.
  - `lan9303_csr_reg_wait()` discards read errors while polling.
  - Device acceptance check only admits chip IDs `0x9303` and `0x9354` despite more IDs being defined.
- Study notes:
  - The driver implements “separated ports” by mirroring 1/2 toward 0 and blocking direct 1<->2 forwarding, then switches to normal bridge mode when both user ports join the same bridge.
  - Tagging is special-tag/VLAN-like, not generic 802.1Q switching; CPU-facing port behavior is central to understanding data flow.
  - Probe sequence is sensitive to EEPROM boot timing and reset GPIO presence.
