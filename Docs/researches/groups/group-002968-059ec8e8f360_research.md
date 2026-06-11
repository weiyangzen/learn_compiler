## `sources/bpf-next/drivers/perf/arm-cmn.c`
- Purpose: perf PMU driver for Arm CMN/CI interconnect fabrics (CMN-600/650/700, CI-700, CMN-S3). It discovers the mesh topology from MMIO discovery tables, exposes event/format sysfs ABI, allocates DTM/DTC resources, and integrates with perf uncore PMU APIs.
- Important symbols/configuration: `struct arm_cmn`, `arm_cmn_node`, `arm_cmn_dtm`, `arm_cmn_dtc`, `arm_cmn_hw_event`; event config bitfields (`CMN_CONFIG_*`, watchpoint config in `config1/config2`); model/part/revision enums; topology helpers like `arm_cmn_node_to_xp()`, `arm_cmn_discover()`, `arm_cmn_init_dtcs()`.
- Dependencies/integration: uses platform/OF/ACPI discovery, perf core callbacks (`event_init/add/del/start/stop/read`, txn hooks), CPU hotplug migration, debugfs map dump, and direct MMIO accessors. Sysfs event visibility is runtime-filtered by discovered node types, revision, active ports, and VC counts.
- Risks/constraints: substantial model- and revision-specific behavior; special PMU offsets for CMN-S3; watchpoint allocation/combining rules are easy to break; group validation depends on shared DTM/DTC occupancy/filter state; discovery rejects isolation-enabled systems to avoid lockups and ignores external nodes/bogus child pointers. CMN-600 multi-DTC behavior and mixed node aliases (`RND` -> `RNI`, `CCLA_RNI` split) are subtle.
- Study notes: key control path is `probe -> discover -> init_dtcs -> init_irqs -> perf_pmu_register`; event scheduling is split between local DTM counters feeding global DTC counters; overflow accounting combines DTM snapshots with DTC high bits; sysfs event tables are large generated attribute arrays, so understanding `arm_cmn_filter_sel()` and `arm_cmn_event_attr_is_visible()` is essential before editing event ABI.

## `sources/bpf-next/drivers/perf/arm-ni.c`
- Purpose: perf PMU driver for Arm NI-700/related NoC PMUs. It discovers a hierarchy of voltage/power/clock domains and component domains, registers one perf PMU per component domain (`CD`), and multiplexes unit event selectors plus CD-global counters.
- Important symbols/configuration: `struct arm_ni`, `arm_ni_cd`, `arm_ni_unit`, `arm_ni_node`; config ABI uses `type`, `nodeid`, `eventid` packed in `attr.config`; `arm_ni_get_pmusel()` finds unit-specific PMU select registers; `arm_ni_init_cd()` builds each PMU instance and unit catalog.
- Dependencies/integration: platform + OF/ACPI matching, perf uncore callbacks, shared IRQ handling with `irq_friend`, CPU hotplug migration, MMIO discovery through child-pointer registers. Sysfs events are generic by NI node class and only shown when a non-secure accessible unit of that type exists.
- Risks/constraints: event validation is shallow beyond type/node existence and counter count; unit access is probed by writing `1` to `pmusela`, which assumes benign semantics; shared IRQ chaining and `cd->id` indexing assume stable hardware domain numbering; 7xx versus non-7xx register layout differences are carried in `hw.flags`.
- Study notes: counter programming is simpler than CMN: each event counter binds directly to a CD PMU counter and a unit-local `pmusela` byte lane; cycle count uses dedicated index `31`; discovery loops walk three hierarchy levels and pre-count `num_cds` before allocating the flexible array.

## `sources/bpf-next/drivers/perf/arm_brbe.c`
- Purpose: Arm64 BRBE helper layer for perf branch stacks. It validates branch sampling filters, programs BRBE system registers, reads branch record banks, translates BRBE metadata into `perf_branch_entry`, and filters records post-capture per event privileges/types.
- Important symbols/configuration: `brbe_branch_attr_valid()`, `brbe_probe()`, `brbe_enable()/disable()`, `brbe_read_filtered_entries()`; banked record access via `select_brbe_bank()` and `get_brbsrc/brbtgt/brbinf_reg()`; `brbe_type_to_perf_type_map`; branch filter synthesis into `BRBFCR_EL1` and `BRBCR_EL1`.
- Dependencies/integration: depends on arm64 sysreg definitions/macros from `arm_brbe.h`/architecture headers and perf arm PMU state (`struct arm_pmu`, `pmu_hw_events`). It is not a standalone PMU driver; it augments CPU PMUs that support BRBE.
- Risks/constraints: support is intentionally narrow to BRBE versions/formats known by the driver; unsupported perf branch filter bits are rejected up front; VHE/hyp-mode handling is special-cased and subtle; privilege/type filtering is partly post-processed because hardware state is merged across all active events, so records may be zero-masked or dropped after capture.
- Study notes: the key design split is hardware filter programming for the union of active events, then per-event software filtering on readout. The record validity states (`full/source-only/target-only`) materially affect which fields are safe to expose.

## `sources/bpf-next/drivers/perf/arm_brbe.h`
- Purpose: public interface for the BRBE helper used by arm64 PMU code.
- Important symbols/configuration: prototypes for probe/enable/disable/invalidate/record-count/filter validation/readout; `#ifdef CONFIG_ARM64_BRBE` provides real declarations versus stubbed fallbacks.
- Dependencies/integration: included by Arm PMU code that wants optional BRBE support; stubbed helpers preserve callers when BRBE is disabled in Kconfig.
- Risks/constraints: fallback `brbe_branch_attr_valid()` warns if called with branch-stack events but always returns `false`; callers must tolerate no-op enable/disable/read paths when the feature is absent.
- Study notes: this header defines the feature boundary cleanly; the actual ABI and filtering behavior live in `arm_brbe.c`.

## `sources/bpf-next/drivers/perf/arm_cspmu/Kconfig`
- Purpose: build-time configuration for the generic Arm CoreSight architecture PMU driver and vendor extension backends.
- Important symbols/configuration: `ARM_CORESIGHT_PMU_ARCH_SYSTEM_PMU` is the base tristate; `NVIDIA_CORESIGHT_PMU_ARCH_SYSTEM_PMU` and `AMPERE_CORESIGHT_PMU_ARCH_SYSTEM_PMU` depend on it and enable vendor-specific attributes/behavior.
- Dependencies/integration: limited to `ARM64 || COMPILE_TEST`; vendor backends are layered rather than standalone.
- Risks/constraints: Ampere stanza indentation is inconsistent with surrounding tabs/spaces; no explicit `select` lines, so vendor modules will not pull in the base automatically outside dependency resolution.
- Study notes: this file shows the intended architecture: one generic driver plus pluggable implementer modules.

## `sources/bpf-next/drivers/perf/arm_cspmu/Makefile`
- Purpose: object build wiring for the CoreSight PMU generic module and vendor backends.
- Important symbols/configuration: `arm_cspmu_module.o` aggregates `arm_cspmu.o`; `nvidia_cspmu.o` and `ampere_cspmu.o` are separate modules gated by their config symbols.
- Dependencies/integration: vendor backends are not linked into the generic object; they register themselves dynamically against the generic driver’s match table.
- Risks/constraints: module separation means probe may defer until backend module loads; that behavior is expected by `request_module_nowait()` in the generic driver.
- Study notes: this layout matches the backend registration API in `arm_cspmu.c`.

## `sources/bpf-next/drivers/perf/arm_cspmu/ampere_cspmu.c`
- Purpose: Ampere-specific backend for CoreSight architecture PMUs, currently focused on AmpereOne MCU PMU event catalogs and filter programming.
- Important symbols/configuration: `struct ampere_cspmu_ctx`; `SOC_PMU_EVENT_ATTR_EXTRACTOR` helpers decode event/threshold/rank/bank fields; large `ampereone_mcu_pmu_event_attrs` and matching format attrs define sysfs ABI; backend overrides `set_cc_filter`, `set_ev_filter`, `validate_event`, `get_name/event_attrs/format_attrs`.
- Dependencies/integration: plugs into generic `arm_cspmu` through `arm_cspmu_impl_register()` and `struct arm_cspmu_impl_ops`; writes vendor aux registers `PMAUXR0..2` for global filter state.
- Risks/constraints: group validation requires all events in use to share identical threshold/rank/bank, because filtering is global not per-counter; `PMAUXR3` is defined but unused; `set_cc_filter()` is intentionally empty because `PMCCFILTR` is RES0.
- Study notes: this backend is small because it reuses generic counter management completely; the substantive logic is vendor ABI definition and “all events must share one filter tuple” enforcement.

## `sources/bpf-next/drivers/perf/arm_cspmu/arm_cspmu.c`
- Purpose: generic uncore perf driver for MMIO Arm CoreSight PMU architecture devices, with dynamic vendor/backend extension support and ACPI APMT or DT CPU association handling.
- Important symbols/configuration: `struct arm_cspmu`, `arm_cspmu_hw_events`, `arm_cspmu_impl_ops/match`; counter-width helpers (`counter_size`, `counter_mask`, `use_64b_counter_reg`); PMU lifecycle in `arm_cspmu_device_probe()`, `arm_cspmu_register_pmu()`, event callbacks, IRQ overflow handler, CPU hotplug ownership migration.
- Dependencies/integration: depends on platform resources, optional page-1 counter window, ACPI APMT metadata, OF `cpus` phandles, perf uncore APIs, and vendor backends registered via module callbacks. Backend loading can be immediate or deferred via `request_module_nowait()`.
- Risks/constraints: many semantics are delegated to firmware/APMT flags, especially atomic 64-bit MMIO access and CPU affinity mapping; event placement distinguishes logical versus physical counter indices, including remapping the cycle counter to logical tail; validation is partly generic and partly backend-defined, so backend bugs can violate shared hardware filter invariants.
- Study notes: this file is the core abstraction layer. The most important seams are `impl.ops` overrides, attribute-group allocation, and the distinction between generic filter registers (`PMEVFILTR/PMEVFILT2R/PMCCFILTR`) and backend-specific aux/filter behavior.

## `sources/bpf-next/drivers/perf/arm_cspmu/arm_cspmu.h`
- Purpose: shared definitions for the generic CoreSight PMU driver and vendor backends.
- Important symbols/configuration: register offsets/bitfields (`PMCFGR`, `PMCR`, `PMIIDR`, `PMPIDR*`), helper macros for sysfs attrs, default event/filter format strings, `ARM_CSPMU_EVT_CYCLES_DEFAULT`, max counter constants, and the core structs `arm_cspmu`, `arm_cspmu_impl_ops`, `arm_cspmu_impl_match`, `arm_cspmu_hw_events`.
- Dependencies/integration: imported by the generic driver plus vendor modules; exposes backend registration API and optional ACPI device lookup helper.
- Risks/constraints: `ARM_CSPMU_EVENT_MASK` and filter masks default to full 64-bit, so backends must narrow/validate explicitly; `to_arm_cspmu()` assumes embedding in `struct pmu`; backend ops contract is informal and relies on callers to supply coherent overrides.
- Study notes: this header is the extension ABI for vendor modules; understanding the ops table is enough to follow how `nvidia_cspmu.c` and `ampere_cspmu.c` plug in.

## `sources/bpf-next/drivers/perf/arm_cspmu/nvidia_cspmu.c`
- Purpose: NVIDIA-specific backend for CoreSight architecture PMUs, supplying large event catalogs, sysfs format variants, custom filter semantics, PMU naming, and extra validation for NVIDIA uncore blocks.
- Important symbols/configuration: `struct nv_cspmu_ctx`; many filter masks/defaults for SCF/MCF/UCF/PCIe/NVLink variants; event/format attribute tables; special handlers such as `ucf_pmu_event_filter()`, `pcie_v2_pmu_validate_event()`, and PCIe target address-filter management (`pcie_tgt_*` structs/functions). Matching is data-driven through `nv_cspmu_match[]`.
- Dependencies/integration: extends generic `arm_cspmu` via `arm_cspmu_impl_register()`, optionally queries associated ACPI devices for `instance_id`, and for PCIe target PMUs maps additional device memory resources to program address-filter blocks outside the standard PMU register window.
- Risks/constraints: several PMUs impose shared filter state across counters/groups; PCIe-v2 treats RP mask and BDF filtering as mutually exclusive and globally constrained; PCIe target address filters have finite shared slots with refcounting, so slot leaks or reset mismatches would be damaging; default “generic” NVIDIA PMU path accepts broad filter masks.
- Study notes: this is effectively a table-driven family of mini-backends under one module. The most nontrivial logic is PCIe target external address-filter programming and validation around shared BDF/address filter hardware.

## `sources/bpf-next/drivers/perf/arm_dmc620_pmu.c`
- Purpose: perf PMU driver for the Arm DMC-620 memory controller PMU, exposing masked/matched address/event counters split across `clkdiv2` and `clk` domains.
- Important symbols/configuration: `struct dmc620_pmu`, shared `struct dmc620_pmu_irq`; sysfs event attrs encode `eventid` and `clkdiv2`; perf format ABI spans `config`=`mask`, `config1`=`match`, `config2`=`invert/incr/event/clkdiv2`; counter programming goes through `dmc620_event_to_counter_control()` and per-counter mask/match/control/value registers.
- Dependencies/integration: platform + ACPI only in this snippet, perf uncore APIs, shared IRQ objects across PMUs on the same interrupt, CPU hotplug migration for the preferred servicing CPU, RCU-protected PMU lists per IRQ.
- Risks/constraints: hardware cannot atomically disable all counters, so the driver restricts groups to at most one hardware event; IRQ handler disables/re-enables every live event around overflow processing to avoid races; shared IRQ lifecycle is nontrivial and uses refcount + global lists; counters are treated as 32-bit with reload at `0x80000000`.
- Study notes: the distinctive part is the IRQ-sharing layer (`dmc620_pmu_irq`) separate from PMU instances. Address mask/match programming is part of the user ABI, so any format change is externally visible.

## `sources/bpf-next/drivers/perf/arm_dsu_pmu.c`
- Purpose: perf PMU driver for Arm DynamIQ Shared Unit cluster PMUs, exposing shared cluster counters and optional cycle counter to perf as an uncore PMU.
- Important symbols/configuration: `struct dsu_pmu`, `struct dsu_hw_events`; fixed common events in sysfs with runtime visibility from `cpmceid_bitmap`; low-level register access is delegated to arch helpers in `<asm/arm_dsu_pmu.h>`; PMCR capability probing in `dsu_pmu_probe_pmu()` determines counter count, counter width, and PMCCNTR presence.
- Dependencies/integration: OF or ACPI used to associate CPUs with a DSU; perf uncore callbacks; CPU hotplug tracks an active owner CPU and migrates perf context/IRQ affinity; IRQ overflow uses DSU-specific overflow bitmap helpers.
- Risks/constraints: direct register accesses require execution on a CPU associated with the DSU and are guarded by `pmu_lock`; grouping is limited only by available counters but branch-stack events and sampling are rejected; hardware quirks are probed by destructive writes to counter registers during init; cycle counter may not exist on newer DSUs.
- Study notes: unlike MMIO uncore PMUs, this one uses system-register style access helpers and a cluster CPU ownership model. The most important concepts are active-vs-associated CPUs and the runtime capability probe that shapes event width/availability.
