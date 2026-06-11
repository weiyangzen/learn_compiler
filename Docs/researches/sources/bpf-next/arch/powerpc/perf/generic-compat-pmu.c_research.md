# Research: sources/bpf-next/arch/powerpc/perf/generic-compat-pmu.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/perf/generic-compat-pmu.c`
Purpose: generic ISA v3 PMU descriptor for POWER systems that support architected PMU features but lack a more specific family driver.

Important symbols/configuration: the file defines architected event constants, alternative-event equivalence table (`generic_event_alternatives`), sysfs event/format attributes, generic/cache translation arrays, and `generic_compute_mmcr()` which delegates to ISA 2.07 helpers then forces `MMCR0_C56RUN` for PMC5/6 usage. `generic_compat_pmu` advertises `PPMU_HAS_SIER | PPMU_ARCH_207S`.

Dependencies/integration: built on `isa207-common.h` helpers for constraints/MMCR/alternatives/disable; registered via `register_power_pmu()` only when `CPU_FTR_ARCH_300` is present; also enables userspace EBB feature bit.

Risks: event coverage is intentionally limited to architected/common events; the backend assumes ISA v3.0+ semantics and does not try to emulate older ISA 2.07 gaps; sysfs exposure and generic event mappings are only as accurate as the architected aliases chosen here.

Study notes: this file is the fallback Book3S backend. It is useful for understanding the backend contract without the complexity of Power5/6/7/8/9/10-specific encodings.
