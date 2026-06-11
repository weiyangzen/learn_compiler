# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/reg.h

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/reg.h`
Purpose: master register/bitfield/EEPROM map for RTL8192D.

Important symbols/configuration: defines IO-space register addresses, BB/RF page offsets, descriptor-related rate masks, CAM/security bits, firmware download bits, EEPROM offsets/defaults, LLT helpers, and many MAC/PHY control bit masks.

Dependencies/integration: nearly every source file here consumes this header; it is the hardware ABI map for register access.

Risks/study notes: this is the most important reference for correlating magic numbers in the C files. There are a few compatibility aliases and mixed naming styles from earlier chips, so always confirm the exact register family before reuse.
