# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/pwrseq.c

Source group: `group-002878-f58b8a1b9863`
Grouped report: `Docs/researches/groups/group-002878-f58b8a1b9863_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/pwrseq.c`
Purpose: materializes power-sequence command arrays for RTL8812 and RTL8821A. These arrays are pure data; another layer parses them and performs register writes/delays/polling.

Important symbols/configuration:
- Per-chip flows are instantiated for power-on, radio-off, card disable/enable, suspend/resume, HW power-down, and LPS enter/leave.
- Each array length is sized from `*_STEPS` macros in `pwrseq.h`, then filled by macro-expanded command lists such as `RTL8821A_TRANS_CARDEMU_TO_ACT`.

Dependencies/integration:
- Depends on `struct wlan_pwr_cfg` and command encoding from `../pwrseqcmd.h`.
- The driver’s power-management code can select a chip-specific flow symbol like `rtl8821A_power_on_flow` or `rtl8812_suspend_flow` and feed it to a generic sequencer.

Risks:
- Because everything is macro-expanded data, mismatches between step-count macros and macro bodies would be hard to spot here.
- There is no runtime validation in this file; correctness relies entirely on `pwrseq.h` definitions.

Study notes:
- Treat this file as the data instantiation companion to `pwrseq.h`.
- The interesting logic is not here; it is in the command definitions and in the consumer that interprets `wlan_pwr_cfg`.
