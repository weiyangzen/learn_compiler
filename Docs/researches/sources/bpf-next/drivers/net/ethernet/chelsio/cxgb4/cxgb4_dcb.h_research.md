# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_dcb.h

Source group: `group-002433-56f563b3ce8a`
Grouped report: `Docs/researches/groups/group-002433-56f563b3ce8a_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_dcb.h`
- Purpose: DCB feature declarations, state enums, firmware-command helper macros, and the per-port cached DCB data structure.
- Important symbols:
  - `CXGB4_DCBX_FW_SUPPORT` / `CXGB4_DCBX_HOST_SUPPORT`: capability bitmasks exposed through DCBNL.
  - `INIT_PORT_DCB_*_CMD(...)`: mailbox command constructors for DCB read/write actions.
  - `IEEE_FAUX_SYNC(...)`: helper that forces IEEE DCB into `FW_ALLSYNCED` after certain updates.
  - `struct port_dcb_info`: authoritative cached per-port DCB state, message bitmap, protocol/app mappings, PFC/PG info.
  - `bitswap_1()`: reverses bit order for PFC representations.
- Dependencies/configuration:
  - Entire feature is compiled under `CONFIG_CHELSIO_T4_DCB`; otherwise only a stub `cxgb4_dcb_state_init()` and `CXGB4_DCB_ENABLED false` remain.
  - Depends on firmware constants and `struct adapter` definitions from wider driver headers.
- Integration role:
  - This header defines the ABI between DCB logic, debugfs reporting, and the main adapter/port structures.
  - The command macros standardize mailbox formatting for all DCB reads/writes in `cxgb4_dcb.c`.
- Risks:
  - `struct seq_tab.width`-style compact fields are not here, but `port_dcb_info` is tightly coupled to firmware layouts and assumes exactly 8 priorities/apps.
  - `IEEE_FAUX_SYNC()` can hide missing firmware stages by advancing state opportunistically.
- Study notes:
  - The enum values and `msgs` bitmap are the key vocabulary for understanding every DCB caller.
  - Compare `supported`, `enabled`, `msgs`, and `dcb_version`: they represent different concerns and are easy to conflate.
