# Research: sources/bpf-next/net/smc/smc_sysctl.c

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_sysctl.c`
- Purpose: registers per-net sysctls for SMC tuning and optionally manages an inheritable BPF-backed handshake control object.
- Important symbols/configuration: `smc_table[]` exposes knobs such as `autocorking_size`, `smcr_buf_type`, `wmem/rmem`, link/connection caps, and max WR counts. Under `CONFIG_SMC_HS_CTRL_BPF`, `proc_smc_hs_ctrl()` and `smc_net_replace_smc_hs_ctrl()` swap `net->smc.hs_ctrl` with module refcounting.
- Integration/risk/study notes: non-init namespaces get a `kmemdup()` of the ctl table and each `.data` pointer is offset from `init_net` to the target `net`, so the table layout must stay structurally parallel to `struct net::smc`. Init defaults are written after registration, and BPF control inheritance is conditional on `SMC_HS_CTRL_FLAG_INHERITABLE`.
