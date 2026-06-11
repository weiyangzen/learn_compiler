# Research: sources/bpf-next/sound/soc/codecs/wm5100-tables.c

Source group: `group-004333-efffb65cadb1`
Grouped report: `Docs/researches/groups/group-004333-efffb65cadb1_research.md`

## `sources/bpf-next/sound/soc/codecs/wm5100-tables.c`
This file is driver data for WM5100 register access policy and reset-state modeling. It defines which registers are volatile, which are readable, and the default reset values for a large subset of the device register map.

Important symbols/configuration:
- `wm5100_volatile_register(struct device *dev, unsigned int reg)`: marks status/interrupt/FX-control registers and all DSP PM/ZM/DM memory ranges as volatile.
- `wm5100_readable_register(struct device *dev, unsigned int reg)`: large allowlist of readable registers plus the same DSP memory ranges.
- `wm5100_reg_defaults[WM5100_REGISTER_COUNT]`: sparse `(register, default_value)` table of reset defaults, covering core control, clocking, FLLs, biasing, I/O gains, mixers, AIFs, EQ/DRC/HPF blocks, GPIO/pad control, IRQ masks, and selected DSP control registers.

Dependencies/integration role:
- Includes `wm5100.h`; all symbolic register names and `WM5100_REGISTER_COUNT` come from there.
- Uses `bool`, `struct device`, and `struct reg_default`; the signatures/data layout match Linux regmap-style callback/default-table integration.
- The readable/volatile predicates are effectively policy gates for register caching and access validation, while `wm5100_reg_defaults` seeds a register cache or reset model.

Risks:
- The readable allowlist is extremely long and hand-maintained; omission bugs are easy, especially for newly added registers.
- The volatile and readable functions both special-case DSP memory by contiguous range checks; any wrong range endpoint would misclassify a large memory window.
- `wm5100_reg_defaults` is sparse rather than dense by address; consumers must interpret it as explicit defaults, not a complete linear image.
- Default values for DSP/EQ/DRC blocks are magic numbers here; without comments beyond register names, semantic intent is hard to audit.

Study notes:
- Start with the two predicate functions: they define access semantics more clearly than the defaults table.
- The defaults table is easiest to understand by block: clock/FLL, mic/headphone detect, input/output gain, AIF formatting, mixer sources/volumes, processing blocks, GPIO/IRQ, then DSP controls.
- Repeated mixer defaults show a strong pattern: source selectors default to `0x0000`, per-input volumes often to `0x0080`, digital volumes to `0x0180`, and many IRQ masks to `0xFFFF`; those patterns help spot anomalies quickly.
