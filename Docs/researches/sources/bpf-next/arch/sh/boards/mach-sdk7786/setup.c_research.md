# Research: sources/bpf-next/arch/sh/boards/mach-sdk7786/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/setup.c`
Purpose: top-level SDK7786 machine setup, device publication, clock registration, I2C handoff, restart/power-off, and SMP registration. Important symbols/configuration: heartbeat/SMSC911x/dual-SMBus devices, `sdk7786_i2c_setup()` which hands I2C control to the FPGA and registers a `max6900`, `sdk7786_clk_init()` which fixes `extal` at 33.333 MHz and registers an FPGA PCIe clock, `sdk7786_restart()` and `sdk7786_power_off()` using FPGA control regs, and `sdk7786_setup()` which also installs `shx3_smp_ops`. Dependencies/integration: heavily dependent on `fpga.c`, `nmi.c`, clock/regulator frameworks, `machine_ops`, and machine vector hooks including `mv_clk_init` / `mv_mode_pins`. Risks/study: power-off waits in `cpu_sleep()` for an ACK bit that older/newer FPGA revisions treat differently; init ordering matters because most subsystems require FPGA discovery first.
