# Research: sources/bpf-next/arch/sparc/lib/GENmemcpy.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/GENmemcpy.S`
This is the generic sparc64 memcpy template used directly or specialized by macro overrides. Important symbols are the override macros (`EX_LD`, `EX_ST`, `LOAD`, `STORE`, `FUNC_NAME`, `PREAMBLE`, `EX_RETVAL`, `XCC`) plus helper return stubs like `GEN_retl_o4_1`; the main routine traps if `len` has bit 31 set, handles 8-byte aligned bulk copies, 4-byte small copies, and byte fallback. Dependencies are mostly macro-provided plus `linux/linkage.h` in-kernel; integration role is the base engine behind `GENcopy_*`. Risks: memcpy-only semantics (no overlap handling), hard-coded thresholds/alignment cases, and fault-return behavior being wrapper-dependent.
