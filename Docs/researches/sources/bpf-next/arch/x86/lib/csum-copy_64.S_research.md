# Research: sources/bpf-next/arch/x86/lib/csum-copy_64.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/csum-copy_64.S`
64-bit assembly implementation of `csum_partial_copy_generic`, performing copy plus checksum accumulation with uaccess-like exception recovery. It handles alignment, 64-byte loops, 8-byte tails, byte/word leftovers, odd-byte rotation, and returns zero checksum on fault. Dependencies include `_ASM_EXTABLE_UA`, register-heavy unrolled loops, and callers in wrapper code that manage access windows and fault-policy expectations. Study point: unlike plain copy routines, checksum folding and odd-byte rotation are integral to correctness.
