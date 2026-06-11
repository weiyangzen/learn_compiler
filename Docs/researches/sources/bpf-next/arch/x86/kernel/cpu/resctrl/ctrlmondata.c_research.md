# Research: sources/bpf-next/arch/x86/kernel/cpu/resctrl/ctrlmondata.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/resctrl/ctrlmondata.c`
- Purpose: applies control-schema updates to hardware domains and toggles AMD I/O allocation (`SDCIAE`) state.
- Important symbols: `resctrl_arch_update_one()`, `resctrl_arch_update_domains()`, `resctrl_arch_get_config()`, `resctrl_arch_io_alloc_enable()`.
- Dependencies/integration: works on `rdt_hw_ctrl_domain.ctrl_val[]`, batches staged configs into `msr_param`, and dispatches updates via `rdt_ctrl_update()` / `smp_call_function_any()`.
- Risks/study notes: `resctrl_arch_update_one()` only succeeds if called on a CPU in the target domain; ranged batching minimizes IPIs but assumes contiguous MSR indices; I/O allocation enable is broadcast to every CPU in every control domain.
