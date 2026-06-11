# Research: sources/bpf-next/drivers/iommu/generic_pt/pt_log2.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/pt_log2.h`
Purpose: low-level bit/log2 helper macros that avoid expensive div/mod and abstract over 32-bit vs 64-bit types. Important symbols are `log2_to_int_t`, `log2_div_t`, `log2_mod_t`, `log2_set_mod_t`, `log2_mul_t`, plus typed `fls_t/ffs_t/ffz_t`. Integration role: almost every range/index/OA computation in generic PT builds on these helpers. Study note: the static assertions here are the sanity net for the subsystem’s pervasive log2 arithmetic style.
