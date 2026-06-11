# Research: sources/bpf-next/drivers/regulator/bd9576-regulator.c

Source group: `group-003122-19bc1d93d0d8`
Grouped report: `Docs/researches/groups/group-003122-19bc1d93d0d8_research.md`

## `sources/bpf-next/drivers/regulator/bd9576-regulator.c`
- Purpose: regulator driver for ROHM BD9576MUF and BD9573MUF, with richer protection configuration and IRQ-backed warning/error reporting on BD9576.
- Important symbols/configuration: `struct bd957x_regulator_data` carries descriptor plus per-rail protection state, limit registers, and IRQ notification metadata; `struct bd957x_data` owns the regulator array and shared regmap. Voltage reporting is customized by `bd957x_list_voltage()` and `bd957x_vout34_list_voltage()` for asymmetric tune encodings. Protection setters `bd9576_set_ocp()`, `_set_uvp()`, `_set_ovp()`, `_set_tw()` map framework requests into chip limit registers and also decide whether notifications should be WARN or ERR. `vouts1_get_fet_res()` lets DT provide `rohm,ocw-fet-ron-micro-ohms`.
- Dependencies: ROHM BD957x MFD headers, regulator core IRQ helper APIs, regmap, firmware properties, optional GPIO for `VOUT1` enable.
- Integration role: `bd957x_probe()` selects BD9573 vs BD9576 ops arrays, adjusts DDR rail base voltage from `rohm,ddr-sel-low`, optionally binds `rohm,vout1-en` GPIO when `rohm,vout1-en-low` is set, registers all regulators, and for BD9576 wires named IRQs (`bd9576-uvd`, `bd9576-ovd`, `bd9576-temp`) into `devm_regulator_irq_helper()`.
- Risks: the driver uses a single static `bd957x_regulators` instance and mutates fields like `fixed_uV`, `ops`, and runtime notification flags, so multiple PMIC instances would share state. Warning/error mode is mutually constrained by hardware; helper checks prevent simultaneous WARN and ERR configuration for the same protection class, but caller expectations may still diverge. VOUTS1 overcurrent limits depend on optional external FET resistance data.
- Study notes: this file is as much about error reporting as regulation. The IRQ mapping paths and the “WARN vs ERR” state bookkeeping are the main logic to inspect.
