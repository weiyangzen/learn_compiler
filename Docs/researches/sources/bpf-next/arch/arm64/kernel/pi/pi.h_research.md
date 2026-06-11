# Research: sources/bpf-next/arch/arm64/kernel/pi/pi.h

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/pi/pi.h`
Purpose: shared header for position-independent early boot code. Important symbols: `__prel64_initconst`, `PREL64`, `prel64_pointer()`, `prel64_to_pointer()`, `dynamic_scs_is_enabled`, relocation/map/init prototypes, and exported early page-table arrays. Dependencies: Linux types plus arm64 MMU/page-table types coming from included headers elsewhere. Integration: provides the PREL64 convention used to avoid absolute references before relocation and declares the narrow PI API surface. Risks/study notes: `prel64_to_pointer()` returns `NULL` for zero offsets only, so callers must preserve zero-initialization semantics; this header is ABI-like for the `arch/arm64/kernel/pi` subset.
