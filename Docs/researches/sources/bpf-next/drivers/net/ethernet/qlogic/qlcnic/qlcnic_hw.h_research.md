# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hw.h

Source group: `group-002627-42ee7d181b32`
Grouped report: `Docs/researches/groups/group-002627-42ee7d181b32_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_hw.h`

Purpose: shared hardware-facing declarations for 82xx/83xx operations, register-table indexing, mailbox command IDs, and exported 82xx helper prototypes.

Important symbols/configuration:
- `enum qlcnic_regs`: logical indices for shared register table entries like `QLCNIC_CRB_DEV_STATE`, `QLCNIC_PEG_ALIVE_COUNTER`, `QLCNIC_FW_API`.
- Access macros: `QLC_SHARED_REG_RD32/WR32` read/write `ahw->reg_tbl`; `QLCRDX/QLCWRX` use `ahw->ext_reg_tbl` for direct additional registers.
- Firmware/mailbox command numbers: `QLCNIC_CMD_*` constants define the firmware ABI used across init, config, stats, RSS/LRO, LED, vport, DCB, and driver-version calls.
- Mailbox response/ownership constants: `QLCNIC_GET_OWNER`, `QLCNIC_MBX_TIMEOUT`, `QLCNIC_MBX_RSP_OK`, async event markers.
- Ring limits: `QLCNIC_MAX_HW_TX_RINGS`, `QLCNIC_MAX_HW_VNIC_TX_RINGS`, `QLCNIC_MAX_TX_RINGS`, `QLCNIC_MAX_SDS_RINGS`.
- Prototypes expose the 82xx backend functions implemented in `qlcnic_hw.c`, plus firmware dump/save-state helpers.

Dependencies:
- Assumes `struct qlcnic_adapter`, `struct qlcnic_hardware_context`, mailbox arg structs, and ring structs defined elsewhere.
- Consumers include `qlcnic_main.c`, `qlcnic_init.c`, and likely 83xx code for shared command IDs.

Integration role:
- Central ABI/header layer between generic driver logic and hardware-specific implementations.
- `enum qlcnic_regs` plus `qlcnic_reg_tbl` in `qlcnic_main.c` are tightly coupled: index order must stay aligned.

Risks:
- Changing command IDs or enum ordering is ABI-breaking across the driver.
- The read/write macros bypass validation; incorrect `reg_tbl`/`ext_reg_tbl` population becomes silent MMIO corruption.

Study notes:
- Treat this file as the driver’s hardware contract.
- Map each exported prototype back to `qlcnic_hw.c` or `qlcnic_main.c` to understand which paths are 82xx-only versus generic dispatch.
