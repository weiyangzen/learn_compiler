# Research: sources/bpf-next/arch/sparc/lib/M7patch.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/M7patch.S`
Defines three runtime patchers: `m7_patch_copyops`, `m7_patch_bzero`, and `m7_patch_pageops`, all using `NG_DO_PATCH` plus `ENTRY/ENDPROC`. Integration role is CPU-specific retargeting of generic/default symbols to M7 implementations, but the visible patch targets are mixed-family in places (`__clear_user -> NGclear_user`, `tsb_init -> NGtsb_init`, `copy_user_page -> NG4copy_user_page`), which is an important coupling note. Main risk is cross-generation symbol dependence and manual branch patching fragility.
