# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_common.c

Source group: `group-002486-f3fefd69e9fd`
Grouped report: `Docs/researches/groups/group-002486-f3fefd69e9fd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_common.c`
- Purpose: shared hardware-control implementation for i40e, combining Admin Queue command wrappers, register-level helpers, device capability discovery, reset/link/NVM handling, and assorted switch/VSI/filter/PHY utilities.
- Important symbols/configuration: `i40e_set_mac_type` and `i40e_init_shared_code` establish device family and PF/port identity; many helpers are thin wrappers around the ABI in `i40e_adminq_cmd.h`; capability and feature gates rely on `hw->mac.type`, firmware/API version helpers, and `hw->caps` bits.
- Major functional areas visible here: AQ debug and shutdown; RSS LUT/key get/set; MAC address read/write; PF/global reset and hardware clearing; PXE handoff; LED/media/PHY helpers; link info and flow control programming; VSI/switch/VEB/macvlan/cloud-filter management; VF messaging; capability discovery parsing; NVM read/erase/update; LLDP/DCB; Tx scheduler bandwidth commands; MDIO clause 22/45 access; DDP package/profile execution and rollback; Rx-control register AQ fallback.
- Dependencies: kernel helpers (`virtchnl`, `bitfield`, delay, PCI, etherdevice) plus driver-local register definitions, device IDs, prototypes, and the libie AdminQ layer. Many routines update cached `hw` state as well as hardware/firmware state.
- Integration role: this is the central translation layer between higher-level driver policy and the NIC’s firmware/register interface. Other driver files call these helpers instead of assembling descriptors or MMIO sequences directly.
- Risks: behavior diverges by MAC revision, firmware version, and capability bits, so call sites must respect feature gating; many routines mix AQ and direct-register fallbacks; retry loops and sleeps are hand-coded; endian packing is pervasive; `_v2` AQ helpers exist because `hw->aq.asq_last_status` is shared state; `i40e_write_profile` mutates section types in the in-memory profile while applying DDP.
- Study notes: best read by subsystem, not linearly. Pair each wrapper with its matching struct/opcode in `i40e_adminq_cmd.h`, and pay attention to special cases for X722, old AQ API versions, and PHY-access capability bits.
