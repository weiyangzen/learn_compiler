# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/pmu.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/pmu.c`
- Purpose: defines canonical PMU event arrays for Intel and AMD Zen tests and computes an errata mask for known overcounting behaviors on certain Intel Atom-family CPUs.
- Important symbols/config: `intel_pmu_arch_events[]`, `amd_pmu_zen_events[]`, `get_pmu_errata()`, global `pmu_errata_mask`, `kvm_init_pmu_errata()`.
- Dependencies/integration/risk/study notes: used by x86 PMU tests and synced into guests from `processor.c`. Risk is model-table maintenance: correctness depends on CPU family/model enumeration staying current, and unsupported/newer models silently fall back to zero errata mask. Study as policy/data, not mechanism.
