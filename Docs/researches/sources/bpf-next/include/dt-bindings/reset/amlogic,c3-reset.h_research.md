# Research: sources/bpf-next/include/dt-bindings/reset/amlogic,c3-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/amlogic,c3-reset.h`
Purpose: Amlogic C3 reset-line IDs partitioned by reset register bank. Important symbols: register-bank comments `RESET0`..`RESET5`, and IDs for USB, MIPI, GE2D, DDR/DOS/NNA/ISP/VC9000E, buses, UART/I2C/PWM/SD/eMMC, and bridge/NIC resets. Dependencies: none. Integration: DTS uses these IDs with the C3 reset controller. Risks/study: there is an alias/overlap at value `106` (`RESET_CVE_NIC_GE2D` and `RESET_CVE_NIC_DW`), so review consumers with that in mind.
