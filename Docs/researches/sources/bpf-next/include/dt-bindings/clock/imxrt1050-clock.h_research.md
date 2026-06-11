# Research: sources/bpf-next/include/dt-bindings/clock/imxrt1050-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imxrt1050-clock.h`
i.MX RT1050 binding is smaller and more MCU-oriented, covering major PLL/PFD sources, muxes, podfs, a few root clocks, DMA, and LCDIF/SEMC/USDHC outputs. Integration is still DTS-to-CCM ABI, but the study focus is on pre-periph/periph and display/UART/USDHC selection rather than huge gate matrices.
