# Research: sources/bpf-next/arch/x86/tools/cpufeaturemasks.awk

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/tools/cpufeaturemasks.awk`
Purpose: generates compile-time required/disabled CPU feature bitmask macros from `cpufeatures.h` plus `.config`. Important logic: builds `feats[]`, `featstat[]`, emits `*_MASKn` and `*_MASK_BIT_SET(x)`. Dependencies: assumes two input files in order and fixed macro naming conventions. Integration role: converts config-time feature selections into consumable C header constants. Risks/study notes: assumes every capability word has at least one feature; AWK numeric behavior and input ordering matter.
