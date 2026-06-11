# Research: sources/bpf-next/drivers/edac/a72_edac.c

Source group: `group-001278-0dc5896f3241`
Grouped report: `Docs/researches/groups/group-001278-0dc5896f3241_research.md`

## `sources/bpf-next/drivers/edac/a72_edac.c`
- Purpose: ARM Cortex-A72 cache/TLB EDAC device driver. It polls per-CPU syndrome registers for L1 I-cache, L1 D-cache, TLB, and L2 errors and reports them through the EDAC device API.
- Important symbols: `SYS_CPUMERRSR_EL1` and `SYS_L2MERRSR_EL1` are the architectural syndrome registers; `report_errors()` decodes `RAMID` and fatality bits; `a72_edac_check()` walks online CPUs filtered by `compat_mask`.
- Dependencies: uses OF CPU nodes (`of_cpu_device_node_get`, `of_match_node`, `edac-enabled` property), SMP cross-calls (`smp_call_function_single`), and EDAC device helpers (`edac_device_alloc_ctl_info`, `edac_device_handle_ce/ue`).
- Integration role: the module self-discovers compatible CPUs at init time, registers a synthetic `platform_device`, then binds a `platform_driver` to expose one EDAC device with two logical blocks per CPU (`L`, count 2).
- Risks: the driver only activates when CPU DT nodes are both compatible and carry `edac-enabled`; no ACPI path is visible. `mesr` is stack-shared across cross-calls but used synchronously (`wait=true`), so behavior depends on that invariant. If no compatible CPUs are found, init silently returns success without registering anything.
- Study notes: the driver clears syndrome registers immediately after reading valid entries, so it acts as both reporter and consumer of pending error state.
