# Research: sources/bpf-next/drivers/ufs/core/ufs_trace.h

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs_trace.h`
- Purpose: tracepoint definitions for UFS controller lifecycle, power management, command flow, UIC commands, UPIUs, and exception events.
- Important symbols: exported enums via `TRACE_DEFINE_ENUM`; trace events such as `ufshcd_clk_gating`, `ufshcd_clk_scaling`, `ufshcd_command`, `ufshcd_uic_command`, `ufshcd_upiu`, `ufshcd_exception_event`; reusable classes `ufshcd_profiling_template` and `ufshcd_template`.
- Dependencies: tracepoint infrastructure, `ufs_trace_types.h`, UFS enum/macros, and controller/device fields used in printk formatting.
- Integration role: stable instrumentation surface for runtime diagnosis and userspace tracing tools; `TRACE_INCLUDE_PATH` points back into `drivers/ufs/core`.
- Risks: trace payload formats are effectively ABI for tooling; enum/string tables must stay synchronized with underlying constants; command trace assumes specific header/TSF byte sizes.
