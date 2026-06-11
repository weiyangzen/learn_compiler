# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz8.c

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz8.c`
- Purpose: KSZ8-family DSA implementation covering reset, VLAN/FDB/MDB/MIB handling, MIIM-over-SMI emulation, CPU-port setup, MTU handling, mirroring, and phylink MAC adjustments.
- Important symbols:
  - Low-level helpers `ksz_cfg`, `ksz_port_cfg`, indirect accessors `ksz8_ind_read8/write8`, table accessors `ksz8_r_table/w_table`.
  - Per-family MTU paths `ksz8863_change_mtu()` vs `ksz8795_change_mtu()`.
  - MIB readers `ksz8_r_mib_cnt()` and `ksz8_r_mib_pkt()` with family-specific counter formats.
  - Dynamic/static MAC table functions, including `ksz8_r_dyn_mac_table()` and `ksz8_r_sta_mac_table()/w_sta_mac_table()`.
  - PHY emulation/translation layer: `ksz8_r_phy()/w_phy()` map Linux MIIM registers onto switch-private SMI register layouts.
  - VLAN helpers `ksz8_port_vlan_filtering/add/del()` and CPU-port bootstrap `ksz8_config_cpu_port()`.
- Dependencies/integration:
  - Relies heavily on chip metadata and ops exposed by unseen `ksz_common.h`/`ksz_device`/`dev->info`.
  - Called by transport drivers and common KSZ scaffolding; this file is the KSZ8-family behavior provider.
  - Uses DSA APIs for FDB dump callbacks, port iteration, CPU-port queries, and phylink port conversion.
- Risks:
  - Many family branches (`ksz88x3`, `ksz8463`, `ksz87xx`, `ksz8895 family`) change register semantics; accidental cross-family reuse is risky.
  - Some operations assume very small tables and linear scans, especially static MAC handling.
  - VLAN `remove_tag` policy allows only one tagging mode per port at a time; the code rejects mixed tagged/untagged membership changes unless no other VLANs exist.
  - Several helper paths ignore return values on intermediate register accesses, especially older-style code.
- Study notes:
  - This file mixes pure hardware programming with Linux-API translation logic; the PHY register emulation section is especially important for phylib behavior.
  - The comments around flow control and BMCR translation are valuable because the hardware bit mappings are irregular and family-specific.
