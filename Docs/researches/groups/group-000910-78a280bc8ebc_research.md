## `sources/bpf-next/arch/x86/events/intel/pt.c`
- Purpose: Intel Processor Trace PMU driver for `perf` on x86. It validates event config, exposes PT capabilities via sysfs, manages AUX buffers/ToPA state, programs PT MSRs, and handles PT PMI/NMI flow.
- Important symbols/config: `pt_pmu`, per-CPU `pt_ctx`, `pt_caps[]`, `PT_CONFIG_MASK`, `RTIT_CTL_*` handling, ToPA helpers (`topa_alloc`, `pt_buffer_*`), address filter support, and PMU callbacks wired in `pt_init()`.
- Dependencies: x86 CPUID/MSR helpers, perf AUX buffer APIs, address-filter core (`perf_event_addr_filters_*`), VMX interaction, and struct definitions from `pt.h` plus `asm/intel_pt.h`.
- Integration role: registers the `intel_pt` PMU, publishes `caps/`, `format/`, and timing sysfs groups, enforces exclusivity with LBR/PT, and bridges perf event lifecycle to PT hardware state.
- Risks: heavy concurrency around PMI/start/stop/pause/resume; correctness depends on precise barriers and `READ_ONCE`/`WRITE_ONCE`. ToPA wrap/marker logic is subtle and architecture-specific. Several branches encode errata workarounds and legacy userspace compatibility, so behavior changes are easy to regress.
- Study notes: track the main control path `pt_event_init` -> `pt_event_add/start` -> `pt_config*` -> `intel_pt_interrupt` -> `pt_event_stop`. Single-range vs ToPA mode, snapshot vs overwrite mode, and VMX-off/PT partial-trace handling are the key mode splits.

## `sources/bpf-next/arch/x86/events/intel/pt.h`
- Purpose: shared Intel PT data structures, buffer metadata, and small helpers/macros for the PT driver.
- Important symbols/config: `TOPA_PMI_MARGIN`, `TOPA_SHIFT`, `sizes()`, `struct topa_entry`, `struct pt_pmu`, `struct pt_buffer`, `struct pt_filter`/`pt_filters`, and per-CPU `struct pt`.
- Dependencies: Linux perf core types, list/local counter types, and PT CPUID sizing constants from included arch headers.
- Integration role: defines the ABI between PT control code and buffer/filter management in `pt.c`; `struct topa_entry` layout must match hardware bitfields exactly.
- Risks: bitfield layout in `struct topa_entry` is hardware-facing and sensitive to compiler/layout assumptions; `struct pt_buffer` state is shared across interrupt and normal paths, so field semantics matter for correctness.
- Study notes: understand `struct pt_buffer` first; most of `pt.c` manipulates its `cur/cur_idx/output_off/head/data_size` fields. `sizes(tsz)` is the decode for ToPA entry size encoding.

## `sources/bpf-next/arch/x86/events/intel/uncore.c`
- Purpose: core framework for Intel uncore PMUs across MSR, PCI, MMIO, and discovery-backed platforms.
- Important symbols/config: global uncore type arrays (`uncore_msr_uncores`, `uncore_pci_uncores`, `uncore_mmio_uncores`), box/PMU registration helpers, event scheduling/constraints (`uncore_assign_events`, `uncore_get_constraint`), CPU hotplug migration, PCI probe/remove, and platform dispatch in `intel_uncore_init()`.
- Dependencies: `uncore.h`, discovery support, PCI subsystem, perf PMU registration, CPU topology/die mapping, hrtimer polling for counters without interrupts, and platform-specific init callbacks declared in headers.
- Integration role: this is the common orchestrator. Platform files populate `intel_uncore_type` tables; this file allocates boxes, binds them to dies/CPUs/devices, registers PMUs, and mediates perf event lifecycle.
- Risks: shared-reg constraint bookkeeping is stateful and lock-sensitive; CPU hotplug migration and PCI disappearance paths can race with active events; partial initialization error paths are long and easy to leak or double-unregister.
- Study notes: read in layers: `intel_uncore_init()` platform selection, then `uncore_type_init()` object construction, then `uncore_pmu_event_init/add/start/stop`, then hotplug/context migration. The framework assumes one collecting CPU per die/package.

## `sources/bpf-next/arch/x86/events/intel/uncore.h`
- Purpose: primary public header for Intel uncore PMU support, defining object model, access helpers, event encoding, and platform hooks.
- Important symbols/config: `struct intel_uncore_type`, `intel_uncore_ops`, `intel_uncore_pmu`, `intel_uncore_box`, `freerunning_counters`, PCI encoding macros, `UNCORE_PMC_IDX_*`, discovery domain/platform init structs, and many inline helpers for MSR/PCI/MMIO address calculation.
- Dependencies: perf core, PCI, APIC/topology, and platform-specific source files that fill `intel_uncore_type` instances and exported globals.
- Integration role: establishes the contract every platform backend uses. The inline helpers centralize how counter/config register addresses are derived across transport types.
- Risks: many fields in `intel_uncore_type` are overloaded by transport or platform (`msr_offset` vs `mmio_offset`, custom `pmu`, `boxes` as discovery tree), so misuse is easy. Free-running event encoding is non-obvious and partly synthetic.
- Study notes: learn `intel_uncore_type` and `intel_uncore_box` first; most other code is plumbing around them. The `is_freerunning_event()` and `uncore_freerunning_*()` helpers explain how pseudo-events map onto read-only counters.

## `sources/bpf-next/arch/x86/events/intel/uncore_discovery.c`
- Purpose: parses Intel uncore PerfMon discovery tables and converts discovered units into generic `intel_uncore_type`/box topology usable by the common uncore framework.
- Important symbols/config: discovery RB trees (`discovery_tables`), `intel_uncore_discovery_type/unit` population, `uncore_discovery_{pci,msr}()`, `__parse_discovery_table()`, generic format attributes, and generic ops for MSR/PCI/MMIO discovered PMUs.
- Dependencies: discovery layout definitions from `uncore_discovery.h`, PCI/MSR accessors, RB-tree helpers, and common uncore registration code.
- Integration role: enables generic uncore support when a CPU exposes discoverable PMON units. It also supplies generic ops and `intel_uncore_generic_init_uncores()` used by the fallback/generic path.
- Risks: die assignment may fall back to discovery order when NUMA data is absent, which is functional but heuristic. Discovery parsing trusts hardware table structure and ignores unsupported/invalid units silently in several places.
- Study notes: separate two concerns: table parsing/building of RB trees, and generic PMU synthesis from those trees. `intel_generic_uncore_assign_hw_event()` is the key bridge from discovery metadata to actual counter/control register addresses.

## `sources/bpf-next/arch/x86/events/intel/uncore_discovery.h`
- Purpose: constants, bit masks, packed discovery-table structures, and prototypes for uncore discovery support.
- Important symbols/config: discovery MSR/device IDs, DVSEC offsets/masks, `GENERIC_PMON_*` masks, `enum uncore_access_type`, `struct uncore_global_discovery`, `struct uncore_unit_discovery`, and RB-tree node structs for discovered types/units.
- Dependencies: consumed by `uncore_discovery.c`, `uncore.c`, and platform files that opt into discovery-backed initialization.
- Integration role: documents the hardware discovery table layout and defines the minimal metadata persisted into runtime RB trees (`pmu_idx`, `id`, `die`, `addr`).
- Risks: structure field widths and bit allocations are hardware ABI; any mismatch breaks discovery parsing. `uncore_discovery_invalid_unit()` is a coarse validity check and may hide partial-table quirks.
- Study notes: use this file as the glossary for `uncore_discovery.c`. `UNCORE_DISCOVERY_PCI_*` extractors explain how PCI-discovered box control addresses are packed.

## `sources/bpf-next/arch/x86/events/intel/uncore_nhmex.c`
- Purpose: Nehalem-EX/Westmere-EX specific uncore PMU backend with multiple box types and unusually complex extra-register constraints.
- Important symbols/config: per-box MSR maps and raw event masks for U/C/B/S/M/R/W boxes; `nhmex_uncore_*` `intel_uncore_type` instances; custom ops/config routines such as `nhmex_bbox_hw_config`, `nhmex_mbox_hw_config`, `nhmex_mbox_get_constraint`, and `nhmex_rbox_get_constraint`.
- Dependencies: generic uncore framework from `uncore.h`, MSR access, perf extra-register machinery, and topology helpers for cbox count capping.
- Integration role: supplies the platform-specific `uncore_msr_uncores` table for NHMEX/WSMEX and implements all special event-routing/match-mask programming rules the common framework cannot express.
- Risks: highest-complexity area in this subset. Shared register allocation for Mbox/Rbox uses custom bit-packed refcount semantics and can rewrite event selectors to alternate equivalent fields. Regressions here are likely subtle and event-specific.
- Study notes: study by box type, not top-to-bottom. `mbox` and `rbox` are the difficult parts because they multiplex extra registers; `ubox/cbox/wbox` are comparatively straightforward. Watch the NHMEX vs WSMEX split via `uncore_nhmex`.

## `sources/bpf-next/arch/x86/events/intel/uncore_snb.c`
- Purpose: platform backends for mainstream client/server uncore generations from Nehalem/SNB through newer client families, including MSR, PCI IMC, and later MMIO-backed uncore blocks.
- Important symbols/config: large PCI ID tables for IMC detection, generic SNB/NHM/ICL/ADL raw masks and register bases, `intel_uncore_type` definitions for cbox/arb/clock/imc/etc., custom IMC PMU/event init for legacy freerunning counters, and later TGL/ADL/LNL/PTL/NVL MMIO/MSR variants.
- Dependencies: common uncore framework plus discovery helpers for PTL-style dynamic MMIO type construction, PCI config/MMIO mapping, and MSR access.
- Integration role: provides most non-server platform-specific uncore inventories and wiring functions like `snb_uncore_cpu_init()`, `adl_uncore_mmio_init()`, `ptl_uncore_cpu_init()`, etc., which `uncore.c` selects by CPU model.
- Risks: this file mutates shared static `intel_uncore_type` objects at init time for different CPUs, so ordering and reuse matter. It mixes legacy custom PMU behavior (SNB IMC freerunning) with newer generic/discovery-driven paths, which makes assumptions easy to misread.
- Study notes: split into eras: early SNB/NHM MSR PMUs, desktop IMC PCI freerunning support, TGL/ADL/LNL MMIO support, then PTL/NVL modern variants. The IMC custom `event_init` is important because it preserves old user-visible encodings while translating to the framework’s freerunning format.
