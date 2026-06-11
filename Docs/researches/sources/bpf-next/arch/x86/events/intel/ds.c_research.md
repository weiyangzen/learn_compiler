# Research: sources/bpf-next/arch/x86/events/intel/ds.c

Source group: `group-000909-6f3651e6c7bb`
Grouped report: `Docs/researches/groups/group-000909-6f3651e6c7bb_research.md`

## `sources/bpf-next/arch/x86/events/intel/ds.c`

- Purpose: implements Intel Debug Store support for BTS and PEBS, including buffer allocation/remapping, PEBS record parsing, data-source decoding, event constraints, and drain paths for multiple PEBS formats including adaptive PEBS and architectural PEBS.
- Important symbols: per-CPU `cpu_debug_store`; PEBS data-source tables such as `pebs_data_source[]`, `lnc_pebs_data_source[]`, `pnc_pebs_l2_hit_data_source[]`, `omr_data_source[]`; drain functions `intel_pmu_drain_pebs_core()`, `_nhm()`, `_icl()`, `_arch_pebs()`; setup helpers `setup_pebs_fixed_sample_data()`, `setup_pebs_adaptive_sample_data()`, `setup_arch_pebs_sample_data()`; buffer lifecycle in `reserve_ds_buffers()` / `release_ds_buffers()`.
- Configuration: PEBS capabilities are selected from `x86_pmu.intel_cap.pebs_format`; adaptive PEBS layout is built from `PEBS_DATACFG_*` bits and recorded in `MSR_PEBS_DATA_CFG`; many uarch-specific `intel_*_pebs_event_constraints[]` tables encode which events may use PEBS and what special flags they need.
- Dependencies: the entire file is anchored on global `x86_pmu`, per-CPU `cpu_hw_events`, perf sample/output helpers, CPU entry area remapping (`cea_set_pte`), MSRs like `MSR_IA32_DS_AREA`, `MSR_IA32_PEBS_ENABLE`, `MSR_IA32_PEBS_BASE`, and hybrid PMU helpers/macros.
- Integration role: this is the Intel perf backend’s main PEBS/BTS engine. It allocates and maps buffers, programs DS/PEBS MSRs, tracks active PEBS modes, converts raw PEBS records into perf sample payloads, and updates event counts for sampled or counter-snapshot records.
- Risks: logic is highly format- and uarch-dependent, with many branches on `pebs_format`, hybrid PMU type, and capability flags; adaptive/arch PEBS assume record-size/layout consistency and explicitly warn if parsed size mismatches; collision handling in older PEBS formats can drop samples; buffer remapping crosses CPUs and requires TLB shootdowns; auto-reload and counter-snapshot paths are subtle and easy to regress.
- Study notes: useful mental split is 1. data-source decoding, 2. DS/BTS/PEBS buffer management, 3. PEBS capability/constraint tables, 4. sample construction/drain pipelines. The `intel_pebs_init()` branch between DS-PEBS and arch-PEBS is the top-level mode switch.
