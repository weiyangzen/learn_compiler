# Research: sources/bpf-next/drivers/fpga/dfl-n3000-nios.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/dfl-n3000-nios.c`
- Purpose: DFL subdriver for Intel PAC N3000’s Nios private feature. It exposes Nios/retimer state via sysfs and instantiates an Altera SPI controller used to reach the MAX10 BMC.
- Important symbols: `struct n3000_nios`, indirect Nios register definitions (`N3000_NS_*`, `N3000_NIOS_*`), sysfs attrs `nios_fw_version`, `retimer_A_mode`, `retimer_B_mode`, `fec_mode`, and probe/remove via `n3000_nios_probe()` / `n3000_nios_remove()`.
- Dependencies: Uses the DFL bus (`struct dfl_device`), `regmap` over a custom MMIO regbus (`n3000_nios_reg_read/write`), 64-bit MMIO accessors (`readq/writeq`), and registers a child `subdev_spi_altera` platform device with `m10_n3000_info`.
- Integration role: Bridges a private FPGA feature into normal Linux abstractions. It waits for Nios retimer init handoff, optionally seeds FEC mode, then exposes SPI so the BMC/flash path can be used even when retimer init failed.
- Risks: Hardware sequencing is subtle. `n3000_nios_init_done_check()` intentionally tolerates missing firmware and failed retimer init, so higher layers can still reach the BMC; callers must not assume healthy retimer state just because probe succeeded. Polling uses loop-count timeouts for performance, so behavior is hardware-latency-sensitive.
- Study notes: The driver’s key design choice is graceful degradation: it keeps SPI/BMC access available for card recovery. FEC mode is read-only from sysfs and always initialized to RS for all links in current code.
