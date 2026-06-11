# Research: sources/bpf-next/drivers/fpga/zynq-fpga.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/zynq-fpga.c`
- Purpose: full-featured Zynq FPGA manager using the PCAP DMA path, SLCR regmap controls, interrupt-driven SG DMA, and bitstream validation.
- Important symbols: extensive register/bit definitions; `zynq_fpga_priv` keeps IRQ, clock, MMIO/regmap, DMA queue state, and completion. Core ops are `write_init`, `write_sg`, `write_complete`, and `state`; `initial_header_size = 128`.
- Dependencies/integration: platform MMIO/IRQ, DMA mapping of `sg_table`, regmap via `syscon`, completion/spinlock synchronization, and FPGA manager core.
- Risks: alignment rules are strict (`sg->offset % 8`, `sg->length % 4`); failures rely on hardware halting DMA cleanly because there is no explicit cancel path. `zynq_fpga_has_sync()` only checks for a swapped sync word pattern, so input format assumptions are narrow.
- Study notes: this is the most stateful manager in the set. The write path hands off from initial queue fill to ISR-driven continuation, then completion logic separately restores shifters/resets and releases partial-reconfig control.
