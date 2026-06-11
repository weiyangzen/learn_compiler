# Research: sources/bpf-next/drivers/ptp/ptp_ocp.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_ocp.c`
- Purpose: very large multi-board Open Compute TimeCard driver covering Facebook/Celestica, Orolia ART, and ADVA variants, with PHC, EEPROM/NVMEM, SPI flash update, serial ports, I2C, timestamp inputs, signal generators, SMA routing, sysfs/debugfs, and DPLL integration.
- Important symbols/config: board MMIO register structs (`ocp_reg`, `tod_reg`, `ts_reg`, `signal_reg`, etc.), resource tables (`ocp_fb_resource`, `ocp_art_resource`, `ocp_adva_resource`, `ocp_adva_x1_resource`), feature caps (`OCP_CAP_BASIC/SIGNAL/FREQ`), SMA selector tables, and `struct ptp_ocp` as the central state object.
- Dependencies: PCI, devlink firmware flashing, platform child registration for I2C/SPI/UART, NVMEM/MTD, PTP core, PPS, DPLL framework, sysfs/debugfs, delayed work, and many board-specific FPGA register blocks.
- Integration role: probe allocates a devlink-backed `ptp_ocp`, creates a custom `timecard` device, allocates IRQ vectors, registers resources from the selected board table, registers the PHC, exposes sideband interfaces, then attaches DPLL pins for SMA routing/state reporting.
- Risks: complexity is high and feature availability is board/firmware-version dependent; resource-table ordering matters because board init runs as a synthetic final resource; `ptp_ocp_init_clock()` writes `servo_drift_p` into both `servo_drift_p` and `servo_drift_i`, which looks like a visible copy/paste bug; multiple user-facing control planes exist simultaneously (`ptp_clock_info`, sysfs, debugfs, devlink, DPLL), increasing state-consistency burden.
- Study notes: the best reading path is resource registration -> board init -> PHC ops -> external source handlers (`ptp_ocp_ts_enable`, `ptp_ocp_signal_enable`) -> sysfs/debugfs controls; the resource tables encode much of the board ABI, including IRQ vector meaning and child device wiring.
