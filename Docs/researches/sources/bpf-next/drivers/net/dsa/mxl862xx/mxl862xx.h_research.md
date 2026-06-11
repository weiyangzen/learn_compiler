# Research: sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx.h

Source group: `group-002373-61ecee5b3fed`
Grouped report: `Docs/researches/groups/group-002373-61ecee5b3fed_research.md`

## `sources/bpf-next/drivers/net/dsa/mxl862xx/mxl862xx.h`
- Purpose: private header defining driver limits, firmware portmap helpers, and all persistent per-port/per-switch state used by `mxl862xx.c`.
- Important symbols/configuration:
  - Hardware sizing constants: `MXL862XX_MAX_PORTS`, `MXL862XX_MAX_BRIDGES`, `MXL862XX_TOTAL_EVLAN_ENTRIES`, `MXL862XX_TOTAL_VF_ENTRIES`.
  - Firmware bitmap helpers: `mxl862xx_fw_portmap_set_bit()`, `clear_bit()`, `is_empty()` operate on firmware `__le16` portmaps.
  - VLAN state model:
    - `struct mxl862xx_vf_vid` tracks one VID in a per-port VLAN Filter block.
    - `struct mxl862xx_vf_block` tracks allocated VF block ID, active count, and software VID list.
    - `struct mxl862xx_evlan_block` tracks allocated ingress/egress EVLAN blocks and active scan windows.
  - Stats model: `struct mxl862xx_port_stats` keeps 64-bit accumulators plus previous raw snapshots for wrap-safe delta accounting.
  - `struct mxl862xx_port` stores bridge/FID state, learning/flood policy, VLAN state, deferred host-flood work, and stats lock.
  - `struct mxl862xx_priv` owns the `dsa_switch`, MDIO device, per-port array, bridge-ID map, resource sizing, and stats work.
- Dependencies:
  - Linux MDIO, workqueue, list, spinlock, and DSA infrastructure.
- Integration role:
  - This file is the contract between the main driver and the firmware/DSA glue: nearly every callback in `mxl862xx.c` reads or mutates these structs.
- Risks:
  - Resource lifetime is stateful but asymmetric: allocation fields exist, but comments already document that hardware blocks are not reclaimed during teardown.
  - `bridges` is indexed by DSA bridge number and uses `0` as “unallocated”, so firmware bridge ID `0` is reserved as `MXL862XX_DEFAULT_BRIDGE`.
- Study notes:
  - The comments are unusually strong and explain intended invariants well, especially around VF scan windows, EVLAN `in_use` vs `allocated`, and stats wrap handling.
