# Research: sources/bpf-next/arch/x86/include/uapi/asm/posix_types.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/posix_types.h`
Purpose: ABI selector for x86 POSIX base types across i386, x32, and x86-64. Important symbols: include dispatch to `posix_types_{32,x32,64}.h`. Dependencies/integration: foundational UAPI type plumbing used transitively by many headers. Risks/study notes: small but central; wrong dispatch breaks broad ABI layout.
