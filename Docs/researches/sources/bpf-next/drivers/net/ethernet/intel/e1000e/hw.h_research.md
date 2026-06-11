# Research: sources/bpf-next/drivers/net/ethernet/intel/e1000e/hw.h

Source group: `group-002480-d09f182abeb0`
Grouped report: `Docs/researches/groups/group-002480-d09f182abeb0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/e1000e/hw.h`

Purpose: low-level hardware model for the e1000e driver: device IDs, silicon/media/PHY enums, descriptor formats, statistics structures, operation tables, and the `e1000_hw` object graph.

Important symbols/configuration:
- Device IDs for all supported parts, including 82571-class constants like `E1000_DEV_ID_82571EB_*`, `E1000_DEV_ID_82574L`, `E1000_DEV_ID_82583V`
- Core enums:
  - `enum e1000_mac_type`, `enum e1000_media_type`, `enum e1000_nvm_type`, `enum e1000_phy_type`, `enum e1000_fc_mode`, `enum e1000_serdes_link_state`
- Descriptor and stats layouts:
  - `union e1000_rx_desc_extended`, `union e1000_rx_desc_packet_split`
  - `struct e1000_tx_desc`, `struct e1000_context_desc`, `struct e1000_data_desc`
  - `struct e1000_hw_stats`, `struct e1000_phy_stats`
- Op-table interfaces:
  - `struct e1000_mac_operations`
  - `struct e1000_phy_operations`
  - `struct e1000_nvm_operations`
- Hardware state containers:
  - `struct e1000_mac_info`, `struct e1000_phy_info`, `struct e1000_nvm_info`, `struct e1000_fc_info`
  - family-specific `dev_spec` unions including `struct e1000_dev_spec_82571 { bool laa_is_present; u32 smb_counter; }`
  - top-level `struct e1000_hw`

Dependencies:
- Includes `regs.h` and `defines.h`, then later `mac.h`, `phy.h`, `nvm.h`, `manage.h`, and finally family headers like `82571.h`.

Integration role:
- This header defines the abstraction boundary used by both generic code and family backends. `82571.c` fills the op tables and per-device fields declared here.

Risks:
- Hardware behavior is expressed through function pointers plus mutable state; incorrect op table selection can mis-drive the device.
- `dev_spec` is a tagged union without type safety beyond `mac.type`.
- Descriptor struct layout is ABI-critical for DMA.

Study notes:
- Treat `struct e1000_hw` as the hardware-centric half of `struct e1000_adapter`.
- The op tables here explain why the rest of the driver can stay largely silicon-agnostic.
- `dev_spec.e82571` is the key 82571-only extension used for LAA tracking and SMBI timeout behavior.
