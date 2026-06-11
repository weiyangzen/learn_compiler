# Research: sources/bpf-next/arch/alpha/Kconfig

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/Kconfig`
- Purpose: Alpha architecture selection and platform-specific configuration matrix.
- Important symbols/config: root `ALPHA` selects many generic capabilities and constraints; machine choice (`ALPHA_GENERIC`, `ALPHA_DP264`, `ALPHA_MARVEL`, etc.); firmware/runtime knobs (`ALPHA_SRM`, `ALPHA_QEMU`, `ALPHA_WTINT`); SMP/CPU count; timer frequency (`HZ_*`); memory setup (`ARCH_SPARSEMEM_ENABLE`); `SRM_ENV`.
- Dependencies: heavily uses `select` to assert Alpha’s generic kernel contracts such as `MODULES_USE_ELF_RELA`, `HAVE_ARCH_SECCOMP_FILTER`, `MMU_GATHER_NO_RANGE`, `ZONE_DMA`, `HAVE_PAGE_SIZE_8KB`.
- Integration role: maps Alpha hardware families and firmware assumptions onto generic arch/Kconfig features and later build flags in `arch/alpha/Makefile`.
- Risks: some booleans encode hardware/firmware compatibility assumptions that materially affect bootability (`ALPHA_SRM`, `ALPHA_QEMU`, `ALPHA_WTINT`, system-type choice); `NR_CPUS` bounds and machine choice alter SMP reachability.
- Study notes: the file is split between “what Alpha supports globally” and “which Alpha platform variant is being targeted”; the latter controls CPU/chipset feature symbols like `ALPHA_EV6`, `ALPHA_TSUNAMI`, `ALPHA_CIA`.
