# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/features.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/features.c`
Defines the PMT feature metadata tables: human-readable names in `pmt_feature_names[]`, layout classification in `feature_layout[]`, and capability-name tables (`pmt_cap_*`, `pmt_caps_*[]`) exported for sysfs decoding. It is pure data/configuration, depended on by discovery and any consumer needing stable feature naming/cap bit interpretation; the main maintenance risk is enum/table drift because IDs, layouts, and cap arrays must stay in lockstep with `intel_pmt_features.h`.
