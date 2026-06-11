# Research: sources/bpf-next/arch/x86/lib/clear_page_64.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/clear_page_64.S`
Provides two 64-bit clearing primitives: `__clear_pages_unrolled` for aligned kernel page zeroing and `rep_stos_alternative` for user-space clearing with exception handling. `rep_stos_alternative` returns uncleared-byte count in `rcx`, has small/word/unrolled paths, and uses uaccess extable fixups to fall back to byte-tail clearing. Integration role is low-level memory clearing for page/user-copy routines. Study note: the file carefully trades throughput against precise fault accounting, especially in the user-clear path.
