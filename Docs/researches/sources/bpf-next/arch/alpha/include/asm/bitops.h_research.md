# Research: sources/bpf-next/arch/alpha/include/asm/bitops.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/bitops.h`
- Purpose: Alpha atomic/non-atomic bit operation implementations and bit-scan helpers.
- Important symbols/config: atomic setters/testers with LL/SC loops, `clear_bit_unlock`, `xor_unlock_is_negative_byte`, `ffz`, `__ffs`, `fls64`, optional EV67 fast paths via `__kernel_cttz/ctlz/ctpop`, `sched_find_first_bit`.
- Dependencies: `<asm/barrier.h>`, Alpha instruction helpers like `__kernel_cmpbge`, `__kernel_extbl`; generic bitops fallbacks/includes.
- Integration role: backend for Linux bitmap/lock-bit operations and scheduler fast-path search helpers.
- Risks: many operations are 32-bit word based (`int *m = ... + (nr >> 5)`), so caller expectations about bit numbering/layout matter. Ordering differs between plain and lock/unlock variants.
- Study notes: this is a good Alpha-specific example of balancing ancient ISA quirks, SMP barriers, and optional CPU-generation intrinsics.
