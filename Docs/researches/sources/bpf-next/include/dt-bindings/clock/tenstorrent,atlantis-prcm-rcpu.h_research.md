# Research: sources/bpf-next/include/dt-bindings/clock/tenstorrent,atlantis-prcm-rcpu.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tenstorrent,atlantis-prcm-rcpu.h`
Purpose: binding constants for Tenstorrent Atlantis PRCM in the RCPU domain, covering both clocks and resets in one header. Important symbols are `CLK_*` IDs for PLL/root/dividers, core/ROM/NoC, DMA, watchdog, timer, PMU/security, QSPI/I2C/UART/SPI/GPIO/CAN, plus `RST_*` indices for matching peripherals. Dependencies/integration: a PRCM clock/reset driver and DT nodes will consume these indices to control domain-local resources. Risks/study notes: clocks and resets share the file but live in separate numeric namespaces; there is no max constant, and new 2026 copyright plus simple flat numbering suggests early ABI formation where ordering should now stay append-only.
