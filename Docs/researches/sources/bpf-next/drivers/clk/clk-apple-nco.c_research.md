# Research: sources/bpf-next/drivers/clk/clk-apple-nco.c

Source group: `group-001094-1135f0e3bc6f`
Grouped report: `Docs/researches/groups/group-001094-1135f0e3bc6f_research.md`

## `sources/bpf-next/drivers/clk/clk-apple-nco.c`
- Purpose: CCF driver for Apple NCO (numerically controlled oscillator) clock channels, modeling a hardware fractional divider based on a phase accumulator and LFSR-encoded coarse divisor.
- Important symbols/configuration: channel register layout (`REG_CTRL`, `REG_DIV`, `REG_INC1`, `REG_INC2`, `REG_ACCINIT`), translation tables in `struct applnco_tables`, LFSR constants, `applnco_div_translate()` / inverse, and channel ops for set/recalc/determine/enable/disable.
- Dependencies: CCF, platform/OF APIs, spinlocks, bitfield helpers, 64-bit math.
- Integration role: probe maps one MMIO region containing multiple evenly spaced NCO channels, builds shared divisor translation tables, registers one CCF clock per channel, and exposes them through a onecell provider.
- Risks: rate programming uses integer formulas and rejects divisors outside a hardware-specific range; `recalc_rate()` returns 0 for unsupported accumulator cases; inferred hardware theory is explicitly “postulated,” so maintainers should validate against hardware behavior carefully.
- Study notes: the top comment is essential. The non-obvious part is that `REG_DIV` is not a linear coarse divisor encoding; the LFSR tables are central to understanding set/recalc behavior.
