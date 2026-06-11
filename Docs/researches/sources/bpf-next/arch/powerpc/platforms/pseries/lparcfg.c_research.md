# Research: sources/bpf-next/arch/powerpc/platforms/pseries/lparcfg.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/lparcfg.c`
- Purpose: implements `/proc/powerpc/lparcfg`, exposing partition configuration and allowing selected entitlement updates on SPLPAR systems.
- Important symbols/config: `h_get_ppp()`, `parse_ppp_data()`, `parse_mpp_data()`, `parse_mpp_x_data()`, `read_lpar_name()`, `lparcfg_write()`, `lparcfg_init()`. Writable parameters are `partition_entitled_capacity`, `capacity_weight`, `entitled_memory`, `entitled_memory_weight`.
- Dependencies: hypervisor calls `H_GET_PPP/H_SET_PPP/H_PIC/H_GET_EM_PARMS`, exported `h_get_mpp()/h_get_mpp_x()`, RTAS/PAPR sysparm for partition name and shared-proc attrs, `lppaca`, `vio_cmo_entitlement_update()`, `pseries_vas_dlpar_cpu()`, DRMEM info.
- Integration role: user-facing reporting/control surface for LPAR CPU/memory entitlements and partition statistics; initialized with `machine_device_initcall`.
- Risks: proc write path accepts ad-hoc `key=value` text, uses legacy `simple_strtoul()`, and maps hypervisor status codes manually; values shown depend on firmware feature presence and DT properties, so output is platform-variable.
- Study notes: SPLPAR path is much richer than non-SPLPAR; `boot_pool_idle_time` is captured at init for later delta-based tools; `show_gpci_data()` opportunistically exposes an affinity score from `H_GET_PERF_COUNTER_INFO`.
