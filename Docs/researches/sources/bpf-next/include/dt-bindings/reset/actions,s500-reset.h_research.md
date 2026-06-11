# Research: sources/bpf-next/include/dt-bindings/reset/actions,s500-reset.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/actions,s500-reset.h`
Purpose: Actions S500 reset-line IDs. Important symbols: a long flat list grouped implicitly by subsystem, covering DMA/storage/display/camera/audio/USB/UART/SPI/I2C/Ethernet/watchdog/debug. Dependencies: none. Integration: DTS reset-controller consumers pass these IDs to assert/deassert specific S500 reset lines. Risks/study: numbering is dense and hardware-facing; preserve exact IDs.
