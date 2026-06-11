# Research: sources/bpf-next/include/uapi/linux/personality.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/personality.h`
Purpose: userspace ABI for execution personality flags and legacy emulation modes. Important symbols are the upper-byte flag bits (`ADDR_NO_RANDOMIZE`, `READ_IMPLIES_EXEC`, etc.), `PER_CLEAR_ON_SETID`, and low-byte `PER_*` personality values with `PER_MASK`. Risks/study: many values are security relevant or alter memory-layout behavior, so they are not just historical curiosities; the clear-on-setid mask is the key policy hook in this file.
