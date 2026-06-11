# Research: sources/bpf-next/arch/x86/kernel/crash_dump_64.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/crash_dump_64.c`
Provides 64-bit crash dump reads of old memory and elfcorehdr access. Key functions are `__copy_oldmem_page()`, `copy_oldmem_page()`, `copy_oldmem_page_encrypted()`, and `elfcorehdr_read()`, with encrypted mapping support via `ioremap_encrypted()`. Dependencies are `ioremap_cache`, `ioremap_encrypted`, `cc_platform_has(CC_ATTR_GUEST_MEM_ENCRYPT)`, and the generic oldmem read path. Integration role is the 64-bit implementation of dump-kernel memory extraction, including SME/guest-encrypted cases; risks are per-page remap overhead and needing correct encrypted-vs-plain mapping to avoid unreadable dump data. Study note: the encrypted variant is a separate exported path because the mapping attribute, not the copy logic, is the critical difference.
