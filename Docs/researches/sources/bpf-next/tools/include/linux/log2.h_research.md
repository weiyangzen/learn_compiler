# Research: sources/bpf-next/tools/include/linux/log2.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/log2.h`
Purpose: integer log2 and power-of-two rounding helpers with constant-folding support. Important symbols: `__ilog2_u32`, `__ilog2_u64`, `is_power_of_2`, `ilog2`, `roundup_pow_of_two`, and `rounddown_pow_of_two`. Dependencies/integration: uses `bitops.h`/`types.h` and arch `fls`/`fls64` implementations. Risk/study note: several helpers document undefined behavior for `n == 0`, and the giant `ilog2` macro exists specifically to stay constant-expression friendly.
