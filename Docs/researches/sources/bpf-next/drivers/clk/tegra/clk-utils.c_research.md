# Research: sources/bpf-next/drivers/clk/tegra/clk-utils.c

Source group: `group-001192-b3b382e4df10`
Grouped report: `Docs/researches/groups/group-001192-b3b382e4df10_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-utils.c`
- Purpose: Small utility file for divider programming math used by Tegra clock code.
- Important symbols/config:
  - `div_frac_get(rate, parent_rate, width, frac_width, flags)` computes encoded divider value with support for fractional dividers, integer-only mode, and round-up semantics.
  - `div_mask(w)` bounds the returned encoded field to register width.
- Dependencies:
  - `do_div` from `asm/div64.h`.
  - Divider behavior flags from `clk.h`, especially `TEGRA_DIVIDER_INT` and `TEGRA_DIVIDER_ROUND_UP`.
- Integration role:
  - Converts requested `rate` and `parent_rate` into Tegra register-field form where hardware stores `(divider - 1)` and may use fractional scaling.
- Risks:
  - Returns `0` both for “rate is zero” and for minimum-divider encoding, so callers must know that zero rate is invalid or separately handled.
  - Saturates silently to field max on overflow.
  - Uses `unsigned parent_rate` while `rate` is `unsigned long`; on wider-rate systems this asymmetry could matter, though likely acceptable for Tegra clocks.
- Study notes:
  - The algorithm first computes divider in “units x1 or fractional units”, then converts to hardware’s minus-one encoding.
  - Integer-divider mode delays fractional multiplication until after division; non-integer mode scales before division.
