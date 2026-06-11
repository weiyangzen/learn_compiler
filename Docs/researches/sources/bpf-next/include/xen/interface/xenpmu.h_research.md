# Research: sources/bpf-next/include/xen/interface/xenpmu.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/xenpmu.h`
- Purpose: Xen PMU virtualization ABI for mode/feature control and shared PMU interrupt data.
- Important symbols: `XENPMU_*` op selectors, version constants, `struct xen_pmu_params`, PMU mode bits `XENPMU_MODE_*`, feature flag `XENPMU_FEATURE_INTEL_BTS`, and shared `struct xen_pmu_data`.
- Dependencies/integration: includes `"xen.h"` and relies on arch-specific `struct xen_pmu_arch` from included arch headers.
- Risks: `xen_pmu_data` contains arch-dependent writable/read-only substructure semantics not visible here. Privileged vs non-privileged guests receive different `domain_id`/`pcpu_id` meanings.
- Study notes: useful as the top-level control plane; architecture-specific PMU payload needs a second header.
