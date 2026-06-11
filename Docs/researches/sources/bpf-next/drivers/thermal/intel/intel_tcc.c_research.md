# Research: sources/bpf-next/drivers/thermal/intel/intel_tcc.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_tcc.c`
Library of Intel TCC helpers: CPU-model-specific masks, TjMax lookup, TCC offset get/set, and core/package temperature reads from architectural MSRs. Important symbols are `struct temp_masks`, `intel_tcc_cpu_ids[]`, `intel_tcc_get_tjmax()`, `intel_tcc_get_offset()`, `intel_tcc_set_offset()`, and `intel_tcc_get_temp()`; dependencies are x86 CPU-ID matching and MSR access, and the main maintenance risk is the long model-to-mask table that must stay aligned with new CPU families.
