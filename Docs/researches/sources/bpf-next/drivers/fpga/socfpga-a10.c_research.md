# Research: sources/bpf-next/drivers/fpga/socfpga-a10.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/socfpga-a10.c`
- Purpose: FPGA manager driver for Arria 10 SoCFPGA partial reconfiguration through FPGA Manager registers.
- Important symbols: `struct a10_fpga_priv`, config-width/CD-ratio helpers, `socfpga_a10_fpga_write_init()`, data path `socfpga_a10_fpga_write()`, completion `socfpga_a10_fpga_write_complete()`, manager state reader.
- Dependencies: MMIO `regmap`, dedicated FPGA data aperture, clock framework, platform/OF binding, FPGA manager core.
- Integration role: Hardware-specific manager for A10 SoCs; it interprets RBF header words to derive encryption/compression and choose CD ratio before streaming PR data.
- Risks: The code only accepts partial reconfiguration (`FPGA_MGR_PARTIAL_RECONFIG`), otherwise returns `-EINVAL`. Header offsets for encryption/compression are hard-coded word indices and must match the bitstream format.
- Study notes: The notable logic is `socfpga_a10_fpga_set_cdratio()`: programming timing depends on both bitstream format and bus width, not just device mode pins.
