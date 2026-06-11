# Research: sources/bpf-next/arch/arm/mach-orion5x/tsx09-common.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/tsx09-common.c`
Purpose: shared support for QNAP TS-x09 Orion boards, mainly power-off sequencing and MAC-address discovery. Key symbols/config: `qnap_tsx09_power_off()` reprograms UART1 to `19200 8n1` and sends `'A'` to a PIC; `qnap_tsx09_eth_data` defaults PHY address to 8; `qnap_tsx09_find_mac_addr()` scans flash pages for a plain-text `xx:xx:xx:xx:xx:xx\n` string. Dependencies/integration: uses `orion5x_tclk`, UART register definitions from `serial_reg.h`, and `ioremap/iounmap`; found MAC bytes are copied into exported Ethernet platform data for board files to reuse. Risks/study notes: MAC search is a heuristic byte scan over mapped NOR pages, not filesystem-aware despite the comment about ext2; it only accepts exact newline-terminated uppercase/lowercase hex format.
