# Research: sources/bpf-next/drivers/cpufreq/bmips-cpufreq.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/bmips-cpufreq.c`
Purpose: basic cpufreq driver for Broadcom BMIPS5000/BMIPS5200 using CPU mode register clock dividers.

- Important symbols/config:
  - `struct cpufreq_compat` maps OF compatible string to BMIPS type, clock multiplier, and number of supported frequencies.
  - `priv` is a global pointer to the matched descriptor.
  - `bmips_cpufreq_get_freq_table()` builds a descending table by dividing the computed base CPU frequency by powers of two.
- Dependencies: MIPS `mips_hpt_frequency`, BMIPS-specific mode register helpers (`read_c0_brcm_mode()`, `change_c0_brcm_mode()`), OF compatible lookup, cpufreq core.
- Integration role: standalone cpufreq driver with generic table verification.
- Risks:
  - Global `priv` means one platform model at a time.
  - Frequency derivation assumes `mips_hpt_frequency * clk_mult` accurately describes CPU rate.
  - No explicit transition notification wrapping in `target_index()`.
- Study notes: this is a minimal divider-switching driver; there is no OPP/regulator involvement and little policy complexity.
