# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/debug-sr.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/debug-sr.c`
- Purpose: nVHE-specific save/restore of host debug-related buffers and registers beyond simple breakpoint/watchpoint register swapping.
- Important symbols/config:
  SPE helpers `__debug_save_spe()`, `__debug_restore_spe()`;
  trace buffer/TRBE helpers `__trace_*`;
  BRBE helpers `__debug_save_brbe()`, `__debug_restore_brbe()`;
  exported switch entry points `__debug_save_host_buffers_nvhe()`, `__debug_switch_to_guest()`, `__debug_restore_host_buffers_nvhe()`, `__debug_switch_to_host()`.
- Dependencies/integration:
  layers on top of common debug-reg swapping from `hyp/debug-sr.h`; integrates SPE, TRBE/TRFCR, BRBE, and host feature flags.
- Risks:
  buffer-generating features must be drained/disabled before guest run to avoid host memory access or data leakage from EL2/guest execution.
  several CPU errata workarounds affect trace buffer re-enable/disable sequencing.
- Study notes:
  good example of how “debug state” extends beyond architected debug registers into sideband tracing/profiling engines.
