# Research: sources/bpf-next/arch/microblaze/include/asm/delay.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/delay.h`
Purpose: busy-wait delay primitives. `__delay()` is a simple decrement loop; `__udelay()` scales microseconds using `loops_per_jiffy`, and `udelay/ndelay` add compile-time bounds checking via undefined `__bad_*delay()` traps. Risk is arithmetic assumptions around `HZ` and `loops_per_jiffy`, documented in detail.
