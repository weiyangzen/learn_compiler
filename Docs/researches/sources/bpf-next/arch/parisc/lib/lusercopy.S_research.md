# Research: sources/bpf-next/arch/parisc/lib/lusercopy.S

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/lib/lusercopy.S`
- Purpose: assembly user-copy core. `lclear_user` zeroes user memory with fault recovery; `pa_memcpy` is a high-performance, fault-aware copy engine used for user/kernel and kernel/kernel transfers.
- Important symbols/deps: `lclear_user`, `pa_memcpy`, required space registers `sr1/sr2/sr3`, alignment-specialized loops, 64-bit `ldd/std` fast paths under `CONFIG_64BIT`, and many `ASM_EXCEPTIONTABLE_ENTRY` fixups. Risk/study notes: this is ABI- and MMU-sensitive assembly; correctness depends on precise fault labels, space-register setup, and tricky unaligned shift-copy logic.
