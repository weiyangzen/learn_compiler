# Research: sources/bpf-next/arch/powerpc/platforms/powermac/low_i2c.c

Source group: `group-000845-33aa4380c44b`
Grouped report: `Docs/researches/groups/group-000845-33aa4380c44b_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/low_i2c.c`
- Purpose: synchronous low-level PowerMac I2C abstraction spanning Keywest MMIO controllers, PMU-mediated I2C, and SMU-mediated I2C, plus platform-function execution over those busses.
- Important symbols/config: `struct pmac_i2c_bus`; host-specific state `struct pmac_i2c_host_kw`; public API `pmac_i2c_find_bus`, `pmac_i2c_open/close/setmode/xfer`, adapter mapping helpers, and pfunc glue in `pmac_i2c_pfunc_handlers`. `pmac_i2c_force_poll` forces early polling until platform devices exist.
- Dependencies: Linux I2C adapter types, OF tree walking, IRQ/timer/completion primitives, PMU/SMU command APIs, `pmf_*` platform-function core, and KeyLargo/UniNorth MMIO definitions.
- Integration role: early machine init probes all bus types, registers synthetic `i2c-powermac` platform devices later, and registers pfunc drivers for a whitelist of I2C-controlled devices such as hwclock, voltage, and temp-monitor nodes.
- Risks: Keywest state machine is timing-sensitive and has dual IRQ/polling modes; the code explicitly uses bogus busy loops when timebase/scheduling cannot be trusted. PMU transfers are retried with long sleeps and small payload limits. Bus discovery on multibus setups depends on OF `reg` encoding conventions.
- Study notes: the file has three layers: transport backends (`kw_*`, `pmu_*`, `smu_*`), generic bus API, and pfunc opcode handlers. For behavior questions, inspect `pmac_i2c_xfer()` plus the selected backend rather than the platform-device layer.
