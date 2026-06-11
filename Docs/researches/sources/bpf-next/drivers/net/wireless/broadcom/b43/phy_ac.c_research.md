# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ac.c

Source group: `group-002773-8c694b8dbd75`
Grouped report: `Docs/researches/groups/group-002773-8c694b8dbd75_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ac.c`
Purpose: minimal 802.11ac PHY backend wiring into the generic PHY framework.

Important symbols/configuration:
- `b43_phy_ac_op_allocate` / `b43_phy_ac_op_free` allocate and release `struct b43_phy_ac`.
- `b43_phy_ac_op_maskset` implements generic PHY register mask/set by writing `B43_MMIO_PHY_CONTROL` then updating `B43_MMIO_PHY_DATA`.
- `b43_phy_ac_op_radio_read` / `..._write` use `B43_MMIO_RADIO24_CONTROL/DATA` for radio register access.
- `b43_phy_ac_op_get_default_chan` picks channel 11 on 2.4 GHz and 36 on 5 GHz.
- TX power hooks are stubs: `recalc_txpower` always returns `B43_TXPWR_RES_DONE`, `adjust_txpower` is empty.
- `b43_phyops_ac` publishes only a subset of PHY operations.

Dependencies/integration:
- Depends on `b43.h` and `phy_ac.h`, and is selected through `b43_phy_allocate()` in `phy_common.c` when `phy->type == B43_PHYTYPE_AC`.
- Its ops table is consumed by the generic PHY/common paths and by `main.c` lifecycle code.

Risks:
- Visible AC support is skeletal. Critical callbacks documented in `struct b43_phy_operations` such as `prepare_structs`, `init`, `software_rfkill`, `switch_analog`, and `switch_channel` are not supplied here, so full AC functionality must come from code not shown or is incomplete.
- TX power management is effectively disabled in this visible implementation.

Study notes:
- This file is best read as scaffolding: it proves AC-PHY is recognized by the framework, but not that AC devices are fully supported.
