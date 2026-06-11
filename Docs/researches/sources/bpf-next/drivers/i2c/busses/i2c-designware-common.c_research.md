# Research: sources/bpf-next/drivers/i2c/busses/i2c-designware-common.c

Source group: `group-001908-b28d1be442a8`
Grouped report: `Docs/researches/groups/group-001908-b28d1be442a8_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-designware-common.c`
- Purpose: shared DW core infrastructure for register-map setup, firmware timing parsing, clock/PM helpers, controller init/disable, IRQ registration, and adapter registration.
- Important symbols/configuration: `i2c_dw_init_regmap()` auto-detects native/swabbed/16-bit register access modes from `DW_IC_COMP_TYPE`; `i2c_dw_fw_parse_and_configure()` parses timings, bus capacitance, and ACPI/OF-specific overrides; supported bus rates are restricted to 100 kHz, 400 kHz, 1 MHz, and 3.4 MHz.
- Dependencies: regmap, OF/ACPI firmware interfaces, runtime PM, clock framework, recovery core, and master/slave backends via `i2c-designware-core.h`.
- Integration role: centralizes almost all non-transport-specific DW setup so PCI/platform wrappers stay thin.
- Risks: register access mode auto-detection is critical and any mismatch breaks all later MMIO; `__i2c_dw_disable()` contains abort/retry logic for “master on hold” edge cases, so power-management or error-path changes must preserve that sequence; `shared_with_punit` alters runtime PM behavior and can mask assumptions in generic callers.
