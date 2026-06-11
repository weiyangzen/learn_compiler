# Research: sources/bpf-next/arch/x86/include/uapi/asm/a.out.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/a.out.h`
Purpose: minimal UAPI definition for legacy `a.out` executable headers. Important symbols: `struct exec`, `N_TRSIZE`, `N_DRSIZE`, `N_SYMSIZE`. Dependencies/integration: userspace ABI compatibility only; likely referenced by old loaders/tooling rather than modern kernel internals. Risks/study notes: legacy layout must not drift even if practically obsolete.
