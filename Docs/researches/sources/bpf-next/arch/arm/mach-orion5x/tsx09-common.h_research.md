# Research: sources/bpf-next/arch/arm/mach-orion5x/tsx09-common.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/tsx09-common.h`
Purpose: small shared interface for TS-x09 board files. Key symbols/config: exports `qnap_tsx09_power_off()`, `qnap_tsx09_find_mac_addr()`, and `qnap_tsx09_eth_data`. Dependencies/integration: consumers include this header to reuse common UART power-off logic and Ethernet platform data. Risks/study notes: the ABI surface is tiny; correctness depends on callers providing the flash window to `qnap_tsx09_find_mac_addr()` before registering Ethernet.
