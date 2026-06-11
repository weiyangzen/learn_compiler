# Research: sources/bpf-next/include/linux/projid.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/projid.h`
Purpose: type-safe kernel/project-ID conversion layer, analogous to kuid/kgid patterns. Important symbols are `projid_t`, `kprojid_t`, `KPROJIDT_INIT`, `INVALID_PROJID`, `OVERFLOW_PROJID`, comparison/validity helpers, and namespace conversion functions `make_kprojid()` / `from_kprojid*()` with `CONFIG_USER_NS`-specific behavior. Integration is user-namespace aware identity handling; risk is silent overflow munging to `OVERFLOW_PROJID` in non-namespace or fallback paths.
