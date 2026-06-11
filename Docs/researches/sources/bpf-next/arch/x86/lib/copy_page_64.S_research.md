# Research: sources/bpf-next/arch/x86/lib/copy_page_64.S

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/copy_page_64.S`
Implements `copy_page` for 64-bit x86, using an `ALTERNATIVE` to choose `rep movsq` on `X86_FEATURE_REP_GOOD` CPUs or a register/unrolled fallback `copy_page_regs`. The fallback copies 64-byte chunks with prefetched source lines and saves/restores `rbx`/`r12`. Integration role is page-sized kernel memory copy on hot paths. Study note: the code assumes exactly 4096-byte pages and is tuned around that fixed size.
