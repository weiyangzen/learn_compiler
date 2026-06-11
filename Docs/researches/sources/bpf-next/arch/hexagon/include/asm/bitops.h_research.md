# Research: sources/bpf-next/arch/hexagon/include/asm/bitops.h

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/bitops.h`
Provides atomic and non-atomic bit operations, bit scans (`ffz`, `fls`, `ffs`, `__ffs`, `__fls`), and ties into generic bitop helpers. The code is built around 32-bit-long assumptions and raw register-clobbering asm sequences. Integration is broad across the kernel; study note is that some “non-atomic” helpers are still implemented atomically because ordinary stores do not invalidate LL/SC reservations on this arch.
