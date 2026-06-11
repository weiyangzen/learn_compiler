# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/hw_common.h

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/hw_common.h`
Purpose: public declarations for shared RTL8192D hardware helpers.

Important symbols/configuration: exports beacon control, generic HW var accessors, LLT writer, EEPROM reader, rate-table updater, GPIO radio check, and key installation.

Dependencies/integration: included by `rtl8192de/hw.c` and other variant code to reuse common hardware routines.

Risks/study notes: this is the common HW surface; most variant drivers layer transport- or platform-specific behavior around these functions rather than replacing them.
