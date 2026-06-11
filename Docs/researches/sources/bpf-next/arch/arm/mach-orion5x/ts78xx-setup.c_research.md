# Research: sources/bpf-next/arch/arm/mach-orion5x/ts78xx-setup.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/ts78xx-setup.c`
Purpose: legacy TS-78xx board file for Orion5x; it maps FPGA registers, initializes core Orion peripherals, and conditionally exposes FPGA-backed RTC, NAND, and RNG devices. Key symbols/config: `TS78XX_FPGA_REGS_*`, `ts78xx_fpga`, `ts78xx_ts_nand_*` buffer/control hooks, `ts78xx_fpga_supports()`, `ts78xx_fpga_attr`, and `ts78xx_mpp_modes`; `MACHINE_START(TS78XX, ...)` is the boot integration point. Dependencies/integration: relies on `orion5x_*` init helpers, platform-device registration, NAND/MTD platform data, and FPGA revision constants from `ts78xx-fpga.h`; sysfs entry is created under `firmware_kobj`. Risks/study notes: sysfs `store` returns `n` even when load/unload fails, so userspace may not see an error; device add/del assumes hot-unplug is safe for consumers; NAND control mixes virtual control and physical data windows intentionally, so address usage must be tracked carefully.
