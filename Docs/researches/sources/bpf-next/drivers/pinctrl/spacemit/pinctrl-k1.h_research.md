# Research: sources/bpf-next/drivers/pinctrl/spacemit/pinctrl-k1.h

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/spacemit/pinctrl-k1.h`
- Purpose: metadata header for the SpacemiT K1/K3 driver.
- Important symbols: `enum spacemit_pin_io_type`, `PIN_POWER_STATE_1V8`, `PIN_POWER_STATE_3V3`, `K1_PIN_IO_TYPE`, `K1_FUNC_PIN`.
- Dependencies: consumed only by `pinctrl-k1.c` in the visible subset.
- Integration role: encodes per-pin IO-voltage capability in `flags` and provides compact initializers for the large static pin tables.
- Risks: despite the `K1_` naming, the same macros/types are reused for K3, so the naming is historical rather than SoC-exclusive.
- Study notes: `gpiofunc` is stored per pin and later used by `gpio_request_enable` to force GPIO mux mode.
