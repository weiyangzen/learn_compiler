# Research: sources/bpf-next/drivers/fpga/socfpga.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/socfpga.c`
- Purpose: FPGA manager driver for older Altera SoCFPGA devices using FPGA Manager registers and an IRQ-assisted config-done path.
- Important symbols: `struct socfpga_fpga_priv`, mode table `cfgmgr_modes[]`, reset/config sequencing (`socfpga_fpga_reset()`, `socfpga_fpga_ops_configure_*()`), IRQ handler `socfpga_fpga_isr()`.
- Dependencies: MMIO, IRQ framework, OF resources/IRQ lookup, FPGA manager framework, completion API.
- Integration role: Full-configuration manager for SoCFPGA, mapping hardware MSEL mode pins into control-register settings and pushing data through a data aperture.
- Risks: No partial reconfiguration support. Several waits use short polling/timeout loops; failure modes surface as `-ETIMEDOUT` with limited diagnostics. Mode support is table-driven and rejects unsupported MSEL values.
- Study notes: Compared with `socfpga-a10.c`, this driver is more reset/IRQ centric and less header-aware; configuration width and CD ratio come from hardware mode pins via `cfgmgr_modes[]`.
