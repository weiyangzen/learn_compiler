# Research: sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-axg-pmx.h

Source group: `group-003011-5c6bd713a2a0`
Grouped report: `Docs/researches/groups/group-003011-5c6bd713a2a0_research.md`

## `sources/bpf-next/drivers/pinctrl/meson/pinctrl-meson-axg-pmx.h`
Purpose: Header defining the AXG pinmux data model and the macros used by SoC descriptor files to declare banks and groups.

Important symbols/configuration:
- `struct meson_pmx_bank`: per-bank mux register metadata (`first`, `last`, `reg`, `offset`).
- `struct meson_axg_pmx_data`: top-level list of AXG mux banks.
- `struct meson_pmx_axg_data`: per-group payload containing only the mux selector `func`.
- `BANK_PMX(...)`: convenience initializer for mux banks.
- `GROUP(grp, f)`: creates a `meson_pmx_group` backed by `grp_pins[]` and inline `meson_pmx_axg_data{ .func = f }`.
- `GPIO_GROUP(gpio)`: same pattern with mux selector `0` for GPIO mode.
- Declares `extern const struct pinmux_ops meson_axg_pmx_ops`.

Dependencies:
- Consumed by SoC descriptor C files and `pinctrl-meson-axg-pmx.c`.
- Relies on `ARRAY_SIZE` and `struct meson_pmx_group` coming from surrounding kernel headers / `pinctrl-meson.h`.

Integration role:
- This header is the schema layer for the AXG-generation drivers in this subset. Most SoC files are mostly repeated use of these macros.

Risks:
- Macro-based inline compound literals make definitions concise but hide type coupling; misuse can compile yet mis-describe hardware.
- `GROUP()` hardwires the convention that a symbol `foo` must have matching `foo_pins[]`; naming errors surface only at compile time.

Study notes:
- Reading this header first makes the large SoC files much easier to parse.
- The distinction from older Meson8-style drivers is that AXG groups store a 4-bit function number, not bank/register/bit tuples.
