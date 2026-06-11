# Research: sources/bpf-next/arch/powerpc/mm/ptdump/bats.c

Source group: `group-000837-0ea76ff4b244`
Grouped report: `Docs/researches/groups/group-000837-0ea76ff4b244_research.md`

## `sources/bpf-next/arch/powerpc/mm/ptdump/bats.c`
Debugfs dumper for 603-style BAT registers. `bat_show_603()` decodes BAT upper/lower register pairs into effective range, physical base, access rights, and WIMG flags; `bats_show()` prints all IBAT/DBAT slots, including high BATs when supported, and `bats_init()` exposes the file under `arch_debugfs_dir`.

Dependencies are BAT SPRs, `mmu_has_feature(MMU_FTR_USE_HIGH_BATS)`, and `pt_dump_size()`. Integration role is purely diagnostic for Book3S_32-style BAT MMUs. Risks are low; output validity depends entirely on correct BAT bit decoding.
