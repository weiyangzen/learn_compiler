# Research: sources/bpf-next/arch/sparc/kernel/entry.h

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/entry.h`
Purpose: declarations and ABI notes shared by trap/entry code. Important symbols: separate `CONFIG_SPARC32` vs `CONFIG_SPARC64` handler prototypes, patch-entry structs, `struct cheetah_err_info`, `struct ino_bucket`, exported TLB/parity/error-report globals. Dependencies: `pt_regs`, trap-block patch metadata, assembly code that relies on exact structure layout. Integration role: documents the C entry points invoked from assembly and the data layouts that assembly trap handlers fill. Risks/study notes: comments explicitly warn that assembly depends on exact `struct cheetah_err_info` and `ino_bucket` layout, so field changes are high-risk ABI breaks inside the kernel.
