# Research: sources/bpf-next/include/linux/rtsx_pci.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rtsx_pci.h`
Purpose: large PCIe Realtek card-reader hardware/API header covering register maps, DMA formats, PHY/power/tuning constants, controller state, ops table, and exported driver helpers. Important symbols: massive register/bit definitions, `struct pcr_ops`, `struct rtsx_cr_option`, `struct rtsx_hw_param`, `struct rtsx_pcr`, PID/version macros, and APIs like `rtsx_pci_write_register`, `rtsx_pci_send_cmd`, `rtsx_pci_dma_transfer`, `rtsx_pci_switch_clock`.
Dependencies/integration: ties PCI resources, DMA buffers, completions, delayed work, OCP handling, PHY access, and SD/MS card logic into one controller abstraction. Risks/study notes: this is register-heavy and stateful; controller behavior depends on chip ID/version, optional ops hooks, and many bitfields, so study should focus on `struct rtsx_pcr` ownership/state transitions and command/DMA submission paths.
