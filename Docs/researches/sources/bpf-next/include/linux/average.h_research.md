# Research: sources/bpf-next/include/linux/average.h

Source group: `group-003743-280c4fcde8de`
Grouped report: `Docs/researches/groups/group-003743-280c4fcde8de_research.md`

## `sources/bpf-next/include/linux/average.h`
- Purpose: macro generator for fixed-precision exponentially weighted moving average helpers with compile-time-validated parameters.
- Important symbols/config: `DECLARE_EWMA(name, _precision, _weight_rcp)` emits a struct plus `init`, `read`, and `add` helpers; compile-time guards enforce constant arguments, `_precision <= 30`, and power-of-two `_weight_rcp`.
- Dependencies: uses `<linux/bug.h>`, `<linux/compiler.h>`, and `<linux/log2.h>`; runtime update path uses `READ_ONCE`, `WRITE_ONCE`, and `ilog2()`.
- Integration role: creates cheap per-type EWMA helpers specialized at compile time rather than a generic runtime-configured implementation.
- Risks/study notes: arithmetic is fixed-point in `unsigned long`, so range/overflow behavior depends on platform word size and chosen precision; `read()` truncates fractional bits; the first sample bypasses smoothing and seeds the accumulator directly.
