# Research: sources/bpf-next/arch/arm64/include/uapi/asm/mman.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/mman.h`
Purpose: arm64 memory-protection UAPI extensions.

Important symbols/configuration: `PROT_BTI`, `PROT_MTE`, and arm64-specific pkey mask overrides adding read/execute-disable bits.

Dependencies/integration: used by `mmap`/`mprotect` callers and libc constants.

Risks/study notes: these bits affect executable mapping semantics and memory-tagging behavior; they are externally visible ABI.
