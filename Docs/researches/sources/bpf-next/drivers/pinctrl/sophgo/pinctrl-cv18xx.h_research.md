# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv18xx.h

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv18xx.h`
- Purpose: shared type/macros header describing CV18xx pin metadata layout.
- Important symbols: `enum cv1800_pin_io_type`, `struct cv1800_pinmux`, `struct cv1800_pinmux2`, `struct cv1800_pinconf`, `struct cv1800_pin`, `PIN_POWER_STATE_1V8`, `PIN_POWER_STATE_3V3`.
- Dependencies: extends generic `struct sophgo_pin` from `pinctrl-sophgo.h`; consumers are the CV18xx core and generated SoC tables.
- Integration role: encodes how SoC tables declare mux registers, optional second mux registers, power domains, and per-pin IO type in `pin.flags`.
- Macro layer: `CV1800_FUNC_PIN`, `CV1800_GENERAL_PIN`, and `CV1800_GENERATE_PIN_MUX2` construct static initializers used heavily by generated files.
- Risks: correct interpretation depends on consistent flag packing with `CV1800_PIN_IO_TYPE`; `CV1800_GENERATE_PIN_MUX2` leaves `mux2.pfunc` unset in this header, so that field must be filled implicitly by layout/initialization assumptions elsewhere.
- Study notes: `cv1800_pin_io_type()` is the main accessor for flags; `CV1800_PINCONF_AREA_SYS` vs `RTC` determines which MMIO region the shared core uses.
