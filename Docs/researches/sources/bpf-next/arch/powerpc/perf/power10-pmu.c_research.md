# Research: sources/bpf-next/arch/powerpc/perf/power10-pmu.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/power10-pmu.c`
- Purpose: POWER10/POWER11 PMU backend built on ISA207 common helpers, with POWER10-specific raw format/sysfs metadata and BHRB handling.
- Important symbols/config: event enums from `power10-events-list.h`, alternative table, DD1 vs later event/group arrays, raw format attributes including `radix_scope` and `config1:thresh_cmp`, `power10_bhrb_filter_map()`, and `struct power_pmu power10_pmu`.
- Dependencies: depends on `isa207-common.*`, perf generic/cache event macros, PVR inspection, MMCRA/MMCR feature bits, and extended-reg support via `PERF_REG_EXTENDED_MASK`.
- Integration role: selects the right generic/cache/sysfs view for POWER10 DD1 vs newer steppings, registers the PMU, enables EBB exposure to userspace, and clones itself for POWER11 with minimal changes.
- Risks: duplicated DD1/non-DD1 tables must stay aligned; raw event encoding is dense and easy to misuse; POWER11 currently inherits POWER10 behavior wholesale except name/PVR gate.
- Study notes: the main customization over `isa207-common` is event cataloging and BHRB filter translation, not low-level constraint solving.
