# Research: sources/bpf-next/include/linux/log2.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/log2.h`
- Purpose: integer log2, power-of-two rounding, and bit-width helpers, constant-foldable where possible.
- Important symbols: `__ilog2_u32/u64`, `is_power_of_2`, `ilog2`, `const_ilog2`, `roundup_pow_of_two`, `rounddown_pow_of_two`, `order_base_2`, `bits_per`, `max_pow_of_two_factor`.
- Dependencies/integration: uses bitops `fls/fls64/fls_long` and compiler builtins for constant evaluation.
- Risks/study notes: several APIs are undefined for `n == 0` (roundup/rounddown variants); macro versions aggressively constant-fold and may evaluate types/sizes differently than function helpers.
