# Research: sources/bpf-next/arch/powerpc/kernel/dt_cpu_ftrs.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/dt_cpu_ftrs.c`
- Purpose: alternative CPU feature discovery path that derives the active `cpu_spec` from an `ibm,powerpc-cpu-features` device-tree description instead of static PVR tables.
- Important symbols: `struct dt_cpu_feature`, `base_cpu_spec`, `dt_cpu_feature_match_table[]`, `dt_cpu_ftrs_init()`, `dt_cpu_ftrs_scan()`, `cpufeatures_process_feature()`, and many `feat_enable_*()` helpers.
- Dependencies: flat DT parsing, memblock allocation, live SPR programming (`LPCR`, `HFSCR`, `FSCR`, `PCR`, PMU regs), `set_cur_cpu_spec()`, early cmdline parsing (`dt_cpu_ftrs=`), and machine-check/PMU helpers.
- Integration role: constructs a synthetic runtime CPU model, enables facilities advertised by firmware, sets user HWCAP bits, installs MMU/PMU/mcheck traits, and captures register state for later `cpu_restore`.
- Risks/study notes: dependency resolution is recursive by phandle and only supports known recipes for some unknown features; it also layers in manual PVR quirks afterward, so DT is not the sole source of truth.
