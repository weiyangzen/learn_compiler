## `sources/bpf-next/arch/x86/events/intel/cstate.c`

- Purpose: exposes Intel C-state residency MSR counters as perf PMUs. It registers up to three read-only PMUs by scope: `cstate_core`, `cstate_pkg`, and `cstate_module`.
- Important symbols: `struct cstate_model` drives per-CPU-family feature masks and quirks; `core_msr[]`, `pkg_msr[]`, `module_msr[]` map perf config IDs to MSRs/sysfs groups; `cstate_pmu_event_init()` validates system-wide counting only, rejects sampling, and selects the MSR; `cstate_probe()` applies model quirks and probes MSR availability.
- Configuration/sysfs: event selectors are fixed `config` values (`event=0x00` etc.) published through PMU event groups; the shared format is `config:0-63`; PMU scopes are `CORE`, `PKG`/`DIE`, and `CLUSTER`.
- Dependencies: Linux perf PMU core, `perf_msr_probe()`, x86 CPU model matching via `x86_match_cpu()`, Intel MSR definitions, topology helpers like `topology_max_dies_per_package()`.
- Integration role: this is a perf-side adapter for free-running hardware residency counters already shared with tools like `turbostat`; init path is `module_init(cstate_pmu_init)` -> CPU match -> probe masks -> register only the supported scoped PMUs.
- Risks: visible quirk handling looks suspicious for KNL, because `KNL_CORE_C6_MSR` writes `pkg_msr[PERF_CSTATE_CORE_C6_RES].msr` instead of `core_msr[...]`; counter access is raw `rdmsrq()` with no sampling/interrupt path, so behavior is tightly tied to correct MSR tables; package scope is conditionally renamed to `cstate_die`, which matters for userspace expectations.
- Study notes: the long comment block is effectively the ABI map between perf event IDs and Intel residency MSRs; most of the file is static capability description plus lightweight perf glue.

## `sources/bpf-next/arch/x86/events/intel/ds.c`

- Purpose: implements Intel Debug Store support for BTS and PEBS, including buffer allocation/remapping, PEBS record parsing, data-source decoding, event constraints, and drain paths for multiple PEBS formats including adaptive PEBS and architectural PEBS.
- Important symbols: per-CPU `cpu_debug_store`; PEBS data-source tables such as `pebs_data_source[]`, `lnc_pebs_data_source[]`, `pnc_pebs_l2_hit_data_source[]`, `omr_data_source[]`; drain functions `intel_pmu_drain_pebs_core()`, `_nhm()`, `_icl()`, `_arch_pebs()`; setup helpers `setup_pebs_fixed_sample_data()`, `setup_pebs_adaptive_sample_data()`, `setup_arch_pebs_sample_data()`; buffer lifecycle in `reserve_ds_buffers()` / `release_ds_buffers()`.
- Configuration: PEBS capabilities are selected from `x86_pmu.intel_cap.pebs_format`; adaptive PEBS layout is built from `PEBS_DATACFG_*` bits and recorded in `MSR_PEBS_DATA_CFG`; many uarch-specific `intel_*_pebs_event_constraints[]` tables encode which events may use PEBS and what special flags they need.
- Dependencies: the entire file is anchored on global `x86_pmu`, per-CPU `cpu_hw_events`, perf sample/output helpers, CPU entry area remapping (`cea_set_pte`), MSRs like `MSR_IA32_DS_AREA`, `MSR_IA32_PEBS_ENABLE`, `MSR_IA32_PEBS_BASE`, and hybrid PMU helpers/macros.
- Integration role: this is the Intel perf backend’s main PEBS/BTS engine. It allocates and maps buffers, programs DS/PEBS MSRs, tracks active PEBS modes, converts raw PEBS records into perf sample payloads, and updates event counts for sampled or counter-snapshot records.
- Risks: logic is highly format- and uarch-dependent, with many branches on `pebs_format`, hybrid PMU type, and capability flags; adaptive/arch PEBS assume record-size/layout consistency and explicitly warn if parsed size mismatches; collision handling in older PEBS formats can drop samples; buffer remapping crosses CPUs and requires TLB shootdowns; auto-reload and counter-snapshot paths are subtle and easy to regress.
- Study notes: useful mental split is 1. data-source decoding, 2. DS/BTS/PEBS buffer management, 3. PEBS capability/constraint tables, 4. sample construction/drain pipelines. The `intel_pebs_init()` branch between DS-PEBS and arch-PEBS is the top-level mode switch.

## `sources/bpf-next/arch/x86/events/intel/knc.c`

- Purpose: Xeon Phi Knights Corner PMU driver. It defines generic/cache event mappings, event constraints, interrupt handling, and PMU operations for this non-architectural Intel PMU.
- Important symbols: `knc_perfmon_event_map[]`, `knc_hw_cache_event_ids[][][]`, `knc_event_constraints[]`, `knc_pmu_handle_irq()`, and the `knc_pmu` descriptor assigned into `x86_pmu` by `knc_pmu_init()`.
- Configuration: exposes standard raw perf format fields `event`, `umask`, `edge`, `inv`, `cmask`; uses KNC-specific global PMU MSRs `MSR_KNC_IA32_PERF_GLOBAL_STATUS`, `_OVF_CONTROL`, `_GLOBAL_CTRL`; only two counters are enabled through `KNC_ENABLE_COUNTER0/1`.
- Dependencies: generic x86 perf core via `../perf_event.h`, APIC IRQ accounting, low-level MSR helpers, and generic sched/event constraint helpers like `x86_schedule_events()` and `x86_get_event_constraints()`.
- Integration role: plugs KNC-specific PMU behavior into the common x86 perf framework, including overflow acknowledgment and user-visible event/cache tables.
- Risks: extremely limited hardware surface with `cntr_mask64 = 0x3`; IRQ handler loops until status clears and hard-stops after 100 iterations, indicating possible stuck-overflow scenarios; raw event usability depends on constraints rather than a large architectural event set.
- Study notes: compared with newer Intel PMUs, this file is compact and mostly declarative. The main architecture-specific behavior is the custom global control/status MSRs and the dedicated IRQ path.

## `sources/bpf-next/arch/x86/events/intel/lbr.c`

- Purpose: manages Intel Last Branch Record support across older model-specific LBRs and newer Architectural LBR, including filter setup, save/restore on context switch, PEBS branch-stack capture, and CPU-family-specific initialization.
- Important symbols: filter bit definitions (`LBR_*`, `ARCH_LBR_*`), `intel_pmu_lbr_add()/del()`, `intel_pmu_lbr_read_*()`, `intel_pmu_lbr_filter()`, `intel_pmu_store_pebs_lbrs()`, and init routines such as `intel_pmu_lbr_init_*()` plus `intel_pmu_arch_lbr_init()`.
- Configuration: branch sample requests are translated through `intel_pmu_setup_sw_lbr_filter()` and optionally `intel_pmu_setup_hw_lbr_filter()` using per-family maps like `nhm_lbr_sel_map`, `snb_lbr_sel_map`, `hsw_lbr_sel_map`, and `arch_lbr_ctl_map`; Architectural LBR support is detected via CPUID leaf 28 and may use XSAVES/XRSTORS-backed task context storage.
- Dependencies: global `x86_pmu`, per-CPU `cpu_hw_events`, perf task context data, MSRs for LBR state, XSAVE support for Arch LBR, branch decoder helpers like `branch_type()`, and sched callbacks through perf.
- Integration role: provides both runtime LBR capture for branch-stack sampling and task-context persistence for call-stack mode. It also integrates with PEBS so PEBS samples can carry filtered LBR stacks.
- Risks: significant CPU-feature matrix and quirk handling, especially the `LBR_FORMAT_EIP_FLAGS2` sign-extension workaround when TSX is unavailable; software filtering can discard/compress entries after hardware capture; call-stack users require careful reset/restore rules across task switches and deep C-state resets; Arch LBR capability-dependent map disabling changes which branch filters are actually supported.
- Study notes: the file naturally splits into 1. raw MSR read/write/reset helpers, 2. task switch save/restore, 3. read/filter/sample export, and 4. per-uarch initialization. `x86_perf_get_lbr()` is the KVM-facing export.

## `sources/bpf-next/arch/x86/events/intel/p4.c`

- Purpose: NetBurst/P4 PMU driver. It models the non-architectural ESCR/CCCR/counter resource graph, maps perf events onto those resources, handles Hyper-Threading-specific routing, and exposes a small PEBS metric mechanism.
- Important symbols: `struct p4_event_bind` and `p4_event_bind_map[]` describe event-to-ESCR/counter bindings; `p4_pebs_bind_map[]` covers PEBS metrics; `p4_pmu_schedule_events()` is the key allocator over counters and ESCRs; `p4_hw_config()` validates/configures raw events; `p4_pmu_handle_irq()` handles NetBurst overflow behavior.
- Configuration: perf configs are packed into custom P4 fields (`cccr`, `escr`, `ht`); generic events are synthesized in `p4_general_events[]`; cache events use `p4_hw_cache_event_ids`; aliases in `p4_event_aliases[]` allow alternate encodings to reduce resource conflicts.
- Dependencies: `asm/perf_event_p4.h` packing/unpacking helpers and event constants, APIC NMI setup, generic x86 perf plumbing, HT topology helpers, and many NetBurst-specific MSRs.
- Integration role: installs the `p4_pmu` backend into `x86_pmu`, populates cache-event lookup tables, and works around multiple NetBurst errata and hardware oddities so perf can schedule/manage these counters.
- Risks: this is heavily resource-constrained hardware with complex scheduling rules, shared ESCRs, thread-specific control bits, broken resources like CCCR1/counter 1, and explicit erratum workarounds; `p4_pmu_schedule_events()` mutates `hwc->config` during test scheduling and documents that this is a hack; `p4_pmu_disable_pebs()` is a FIXME and intentionally leaves metric state enabled.
- Study notes: the central concept is that P4 events are not simple event-select fields; they are bindings over ESCR + CCCR + allowed counters, sometimes per-thread. The scheduling allocator is the core logic worth studying first.

## `sources/bpf-next/arch/x86/events/intel/p6.c`

- Purpose: minimal P6-family PMU backend for older Intel CPUs. It supplies generic/cache event maps, a few counter constraints, basic enable/disable operations, and one stepping-specific RDPMC quirk.
- Important symbols: `p6_perfmon_event_map[]`, `p6_hw_cache_event_ids[][][]`, `p6_event_constraints[]`, `P6_NOP_EVENT`, `p6_pmu_disable_all()/enable_all()`, and the `p6_pmu` descriptor installed by `p6_pmu_init()`.
- Configuration: raw perf format fields are `event`, `umask`, `edge`, `pc`, `inv`, `cmask`; disabling a counter is implemented by programming `P6_NOP_EVENT` rather than per-counter local enable bits; counters are treated as effectively 32-bit via sign extension even though 40 bits exist physically.
- Dependencies: generic x86 perf helpers like `x86_pmu_hw_config()`, `x86_schedule_events()`, `x86_get_event_constraints()`, MSR definitions `MSR_P6_EVNTSEL0` / `MSR_P6_PERFCTR0`, and CPU model matching for the Pentium Pro quirk.
- Integration role: provides the legacy PMU implementation used by the common x86 perf layer and fills the shared `hw_cache_event_ids` table for cache-event translation.
- Risks: only two counters (`cntr_mask64 = 0x3`) and a single global enable path via `PerfEvtSel0`; correctness depends on the NOP-event disable convention; older Pentium Pro stepping disables userspace RDPMC through `p6_pmu_rdpmc_quirk()`.
- Study notes: this file is straightforward compared with later Intel PMUs. The key unusual detail is the effective 32-bit counter semantics despite 40-bit storage.
