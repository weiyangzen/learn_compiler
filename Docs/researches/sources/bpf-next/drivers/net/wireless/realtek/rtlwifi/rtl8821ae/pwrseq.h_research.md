# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/pwrseq.h

Source group: `group-002878-f58b8a1b9863`
Grouped report: `Docs/researches/groups/group-002878-f58b8a1b9863_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/pwrseq.h`
Purpose: defines the power-state transition programs for RTL8812 and RTL8821A as macro-encoded `wlan_pwr_cfg` command sequences, plus exported flow aliases for PCIe use.

Important symbols/configuration:
- Step-count macros (`RTL8812_TRANS_*_STEPS`, `RTL8821A_TRANS_*_STEPS`) dimension the arrays built in `pwrseq.c`.
- Transition macros encode register offset, cut/fab/interface mask, base, command type, bitmask, and value for states like `CARDEMU`, `ACT`, `SUS`, `PDN`, and `LPS`.
- Alias macros (`RTL8821A_NIC_PWR_ON_FLOW`, `RTL8812_NIC_LPS_ENTER_FLOW`, etc.) give the rest of the driver chip-specific symbolic entry points.

Dependencies/integration:
- Uses `PWR_*` command/mask definitions from `pwrseqcmd.h`.
- Includes BT coexist header, reflecting that some sequencing choices are interface/coexistence-sensitive.
- Central to low-level PM bring-up/tear-down: it defines what the generic power-sequence executor will do.

Risks:
- These transitions are register-accurate recipes; any stale bit assignment or interface mask mistake can brick bring-up or suspend/resume.
- Comments indicate differing USB/SDIO/PCIe behavior inside the same macro bodies; wrong interface selection in the caller would execute the wrong subset.
- The macros are large and repetitive, so review/debug is difficult.

Study notes:
- Read by state machine: `CARDEMU <-> ACT`, `CARDEMU <-> SUS`, `CARDEMU <-> PDN`, `ACT <-> LPS`.
- The header doubles as documentation for chip power architecture; `pwrseq.c` is just the concrete array export.
