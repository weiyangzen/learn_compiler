# Research: sources/bpf-next/arch/powerpc/include/asm/kup.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kup.h`
Top-level KUAP/KUEP interface with per-subarch inclusion points. It defines access-direction flags, config-gated setup functions (`setup_kup`, `setup_kuep`, `setup_kuap`), exported policy toggles (`disable_kuep`, `disable_kuap`), and wrapper helpers such as `bad_kuap_fault`, `kuap_lock`, `kuap_save_and_lock`, and restore/assert functions that no-op when KUAP is disabled or unsupported. Dependencies are `linux/pgtable.h` plus book3s/nohash variant headers selected by config. Risk/study note: callers must tolerate many wrappers compiling away entirely; security behavior depends on `mmu_has_feature(MMU_FTR_KUAP)`, not just `CONFIG_PPC_KUAP`.
