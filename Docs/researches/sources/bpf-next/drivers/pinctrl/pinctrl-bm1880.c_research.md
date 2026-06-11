# Research: sources/bpf-next/drivers/pinctrl/pinctrl-bm1880.c

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-bm1880.c`
- Purpose: static table-driven SoC pinctrl driver for Bitmain BM1880, with one large pin database plus MMIO pinmux/pinconf logic.
- Important symbols: `bm1880_pins[]`, the massive `enum bm1880_pinmux_functions`, `bm1880_pctrl_groups[]`, `bm1880_pmux_functions[]`, `bm1880_pinconf[]`, `bm1880_pinmux_set_mux()`, and `bm1880_pinconf_cfg_{get,set}()`.
- Dependencies/integration: platform MMIO driver using pinctrl core, generic pinconf parsing, and utility helpers from local `core.h`/`pinctrl-utils.h`; all functional routing is encoded in static C tables rather than DT-specific function maps.
- Behavior notes: groups correspond to named peripheral routes, mux writes operate directly on per-pin 2-bit selectors inside `BM1880_REG_MUX`, and pinconf shares the same register words for pull, Schmitt, slew, and drive-strength control.
- Risks/study notes: `bm1880_pinconf_cfg_get()` reads drive strength with `!!(regval & BIT(bit_offset))`, but `drv_bits` can be multi-bit (`0x03` or `0x02`), so the getter appears to collapse a field into one bit and can misreport strengths. This file is otherwise dominated by static mapping data, so cross-checking tables against datasheet mux values is the main study task.
