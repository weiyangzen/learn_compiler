# Research: sources/bpf-next/drivers/fpga/xilinx-selectmap.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/xilinx-selectmap.c`
- Purpose: SelectMAP transport driver layered on `xilinx-core`, writing configuration bytes directly to an MMIO aperture.
- Important symbols: `struct xilinx_selectmap_conf` embeds `xilinx_fpga_core` plus `base`; `xilinx_selectmap_write()` emits each byte with `writeb`; probe optionally acquires `csi` and `rdwr` GPIOs, both active low but driven high here.
- Dependencies/integration: platform driver, OF-compatible list for specific 7-series families, and `xilinx_core_probe()` for shared sequencing.
- Risks: no batching or width optimization; one-byte MMIO writes may be slow. Optional `csi`/`rdwr` GPIOs are acquired but not referenced later, implying they are configured once and left static.
- Study notes: this is the cleanest example of how little a transport driver needs when the common sequencing sits in `xilinx-core.c`.
