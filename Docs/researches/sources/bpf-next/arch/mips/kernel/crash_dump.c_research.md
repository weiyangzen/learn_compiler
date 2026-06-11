# Research: sources/bpf-next/arch/mips/kernel/crash_dump.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/crash_dump.c`
- Purpose: exposes old-memory page copying for crash dump reads.
- Important symbols: `copy_oldmem_page`.
- Dependencies/integration: uses `kmap_local_pfn`, `copy_to_iter`, `kunmap_local`; participates in `CONFIG_CRASH_DUMP` oldmem access.
- Risks/study notes: minimal wrapper, but correctness depends on caller-provided PFN/offset bounds and iterator handling.
