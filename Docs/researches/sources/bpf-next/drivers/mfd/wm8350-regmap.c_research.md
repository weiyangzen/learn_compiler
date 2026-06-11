# Research: sources/bpf-next/drivers/mfd/wm8350-regmap.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm8350-regmap.c`
- Purpose: WM8350 regmap metadata file. It centralizes register readability, writability, volatility, and “precious” clear-on-read status handling.
- Important symbols/config: `wm8350_reg_io_map[]` is the core table of per-register access masks; `wm8350_readable()/writeable()/volatile()` turn that metadata into regmap predicates; `wm8350_writeable()` also consults `wm8350->unlocked` to block writes to function-select and charger-control registers while locked; `wm8350_precious()` marks interrupt status registers as special; `wm8350_regmap` sets 8-bit register addresses, 16-bit values, maple cache, and the access callbacks.
- Dependencies/integration: consumed by the WM8350 bus driver and enforced by all higher-level core/GPIO/IRQ code through regmap.
- Risks: access predicates index directly into `wm8350_reg_io_map[]`, so correctness relies on `max_register` protecting bounds; the file contains policy only, so any table error silently skews all register I/O.
- Study notes: this file is the authoritative source for which registers are cacheable vs volatile and which status registers must not be cached due to clear-on-read behavior.
