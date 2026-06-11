# Research: sources/bpf-next/arch/x86/events/intel/lbr.c

Source group: `group-000909-6f3651e6c7bb`
Grouped report: `Docs/researches/groups/group-000909-6f3651e6c7bb_research.md`

## `sources/bpf-next/arch/x86/events/intel/lbr.c`

- Purpose: manages Intel Last Branch Record support across older model-specific LBRs and newer Architectural LBR, including filter setup, save/restore on context switch, PEBS branch-stack capture, and CPU-family-specific initialization.
- Important symbols: filter bit definitions (`LBR_*`, `ARCH_LBR_*`), `intel_pmu_lbr_add()/del()`, `intel_pmu_lbr_read_*()`, `intel_pmu_lbr_filter()`, `intel_pmu_store_pebs_lbrs()`, and init routines such as `intel_pmu_lbr_init_*()` plus `intel_pmu_arch_lbr_init()`.
- Configuration: branch sample requests are translated through `intel_pmu_setup_sw_lbr_filter()` and optionally `intel_pmu_setup_hw_lbr_filter()` using per-family maps like `nhm_lbr_sel_map`, `snb_lbr_sel_map`, `hsw_lbr_sel_map`, and `arch_lbr_ctl_map`; Architectural LBR support is detected via CPUID leaf 28 and may use XSAVES/XRSTORS-backed task context storage.
- Dependencies: global `x86_pmu`, per-CPU `cpu_hw_events`, perf task context data, MSRs for LBR state, XSAVE support for Arch LBR, branch decoder helpers like `branch_type()`, and sched callbacks through perf.
- Integration role: provides both runtime LBR capture for branch-stack sampling and task-context persistence for call-stack mode. It also integrates with PEBS so PEBS samples can carry filtered LBR stacks.
- Risks: significant CPU-feature matrix and quirk handling, especially the `LBR_FORMAT_EIP_FLAGS2` sign-extension workaround when TSX is unavailable; software filtering can discard/compress entries after hardware capture; call-stack users require careful reset/restore rules across task switches and deep C-state resets; Arch LBR capability-dependent map disabling changes which branch filters are actually supported.
- Study notes: the file naturally splits into 1. raw MSR read/write/reset helpers, 2. task switch save/restore, 3. read/filter/sample export, and 4. per-uarch initialization. `x86_perf_get_lbr()` is the KVM-facing export.
