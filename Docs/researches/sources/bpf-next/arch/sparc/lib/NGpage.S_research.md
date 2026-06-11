# Research: sources/bpf-next/arch/sparc/lib/NGpage.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/NGpage.S`
Contains Niagara `NGcopy_user_page`, `NGclear_page`, `NGclear_user_page`, and `niagara_patch_pageops`. The page routines directly switch `%asi` to `ASI_BLK_INIT_QUAD_LDD_P`, use block loads/stores over `PAGE_SIZE`, and restore `%asi` plus `membar #Sync`; the bottom patch function rewires the generic symbols to these implementations. Study note: unlike UltraSPARC page ops, this file explicitly notes it avoids D-cache alias/FPU concerns.
