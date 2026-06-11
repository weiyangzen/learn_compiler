# Research: sources/bpf-next/arch/loongarch/lib/tishift.S

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/tishift.S`
- Purpose: compiler runtime helpers for 128-bit shifts: `__ashlti3`, `__ashrti3`, `__lshrti3`.
- Important symbols: helpers use register-pair shift composition and `maskeqz`/`masknez` to select cross-64-bit behavior when shift counts cross the 64-bit boundary.
- Dependencies/integration: only built when `CONFIG_ARCH_SUPPORTS_INT128`; satisfies compiler-generated `__int128` operations.
- Risks/study notes: pure ABI helper code; the masking logic is dense but important for avoiding branches on boundary shifts.
