## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pa_pmu.c`
- Purpose: HiSilicon Protocol Adapter uncore PMU driver built on the shared `hisi_uncore_pmu` framework; exposes 8 64-bit counters, IRQ overflow handling, and optional packet filters.
- Important symbols: `PA_*` MMIO offsets, `PA_NR_COUNTERS`, `PA_EVTYPE_MASK`, `struct hisi_pa_pmu_int_regs`, and the filter helpers around `tgtid`, `srcid`, and `tracetag`.
- Configuration surface: sysfs `format/` encodes `event` in `config` and filter fields in `config1`; sysfs `events/` differs by matched device variant (`h32pa_v2`, `h32pa_v3`, `h60pa`).
- Dependencies: relies heavily on [`hisi_uncore_pmu.c`](sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pmu.c) for perf core integration, IRQ setup, CPU hotplug ownership, and topology parsing; hardware variant data comes from ACPI match data and `dev_info->private`.
- Integration role: probe initializes topology (`sicl_id`, `index_id` required), maps registers, selects variant-specific attribute groups/interrupt layout, then registers a perf PMU with a topology-derived name like `hisi_sicl%d_pa%d`.
- Risk: filter programming is global register state, not per-counter state; enabling or clearing a filter for one event can affect another simultaneously active event.
- Risk: this file depends on `HISI_PMU_EVENT_ATTR_EXTRACTOR(...)`, and the macro in the header reads `event->attr.config` unconditionally, so these `config1` filters appear to decode from the wrong field.
- Study notes: `hisi_uncore_pa_ops` is the central wiring point; `hisi_pa_pmu_dev_probe()` shows the minimum fields each concrete HiSilicon PMU must populate before calling `hisi_pmu_init()`.

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pmu.c`
- Purpose: shared HiSilicon uncore PMU framework implementing generic perf PMU hooks, sysfs helpers, IRQ overflow handling, event scheduling, CPU hotplug migration, and topology discovery.
- Important symbols: `struct hisi_pmu`, `struct hisi_uncore_ops`, `hisi_uncore_pmu_event_init/add/del/start/stop/read`, `hisi_uncore_pmu_isr`, and `hisi_uncore_pmu_online_cpu/offline_cpu`.
- Dependencies: Linux perf core, cpuhotplug, IRQ APIs, MPIDR topology decoding, and per-driver `ops` callbacks for register-specific behavior.
- Integration role: concrete drivers provide MMIO details and event lists, then reuse this file for almost all perf lifecycle handling; `hisi_pmu_init()` is the final adapter that fills `struct pmu`.
- Event model: shared uncore counters reject sampling and per-task use, force all events onto a single owner CPU, validate group size against `num_counters`, and reload counters to `2^(counter_bits-1)` to make overflow handling safer.
- Topology logic: `hisi_read_sccl_and_ccl_id()` interprets MPIDR differently for TSV110 MT, other MT parts, and non-MT parts; `hisi_pmu_cpu_is_associated_pmu()` and the hotplug callbacks use that to prefer nearby CPUs.
- Risk: the framework assumes concrete PMU filter state is safe to toggle per event; that is only true if the underlying PMU has per-counter filter registers, which several concrete drivers here do not.
- Study notes: the key reading path is `event_init` -> `add` -> `start` -> IRQ `event_update/set_event_period`; understanding those functions makes the concrete drivers much easier to read.

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_pmu.h`
- Purpose: common HiSilicon uncore PMU ABI for drivers under `drivers/perf/hisilicon/`; defines shared structs, helper macros, and exported function prototypes.
- Important symbols: `struct hisi_uncore_ops`, `struct hisi_pmu_dev_info`, `struct hisi_pmu_hwevents`, `struct hisi_pmu_topology`, `struct hisi_pmu`, `HISI_EVENTID_MASK`, and `HISI_GET_EVENTID`.
- Configuration helpers: `HISI_PMU_FORMAT_ATTR` and `HISI_PMU_EVENT_ATTR` build sysfs attributes; `HISI_PMU_EVTYPE_SHIFT(idx)` encodes four 8-bit event selectors per 32-bit register.
- Dependency role: every HiSilicon concrete PMU driver includes this header and must populate `ops`, `pmu_events.attr_groups`, counter sizing, topology, and `dev_info`.
- Risk: `HISI_PMU_EVENT_ATTR_EXTRACTOR(name, config, hi, lo)` ignores its `config` argument and always extracts from `event->attr.config`; all drivers using it for `config1` filters appear wrong as written.
- Risk: `HISI_MAX_COUNTERS` is fixed at `0x18`; drivers with more counters would silently outgrow `hw_events[]` and `used_mask`.
- Study notes: the topology union explains the SCCL/SICL/SCL naming differences seen across drivers; read this before interpreting `sccl_id`, `sicl_id`, and `index_id` checks elsewhere.

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_sllc_pmu.c`
- Purpose: HiSilicon SLLC uncore PMU driver for v2/v3 hardware, again layered on the generic `hisi_uncore_pmu` framework.
- Important symbols: `struct hisi_sllc_pmu_regs` abstracts register layout differences; filter helpers manage `tgtid_min/max`, `srcid_cmd/msk`, and `tracetag_en`.
- Configuration surface: one shared `format/` group plus event lists for v2/v3; both versions expose 8 counters and 64-bit counter width.
- Dependencies: ACPI match data selects `private` register tables; generic framework supplies IRQ registration, hotplug ownership, perf ops, and topology parsing.
- Integration role: probe requires `sccl_id` and `index_id`, maps MMIO, reads version, installs generic ops, and registers a PMU named `hisi_sccl%d_sllc%d`.
- Risk: filter enable bits live in shared control registers, so concurrent events with different filter requirements can overwrite each other.
- Risk: same extractor-macro issue from the header likely breaks every `config1` filter field in this driver.
- Study notes: `hisi_sllc_pmu_write_evtype()` shows the standard HiSilicon pattern of packing four 8-bit selectors per register; `hisi_sllc_v2_pmu_regs` vs `hisi_sllc_v3_pmu_regs` are the main hardware delta.

## `sources/bpf-next/drivers/perf/hisilicon/hisi_uncore_uc_pmu.c`
- Purpose: HiSilicon UC (unified cache) uncore PMU driver with extra filter logic and a documented v2 counter-write erratum workaround.
- Important symbols: `HISI_UC_*` register definitions, `hisi_uc_pmu_check_filter()`, tracetag/srcid/uring filter helpers, and `hisi_uc_pmu_write_counter()` with the `HISI_PMU_V2` erratum path.
- Configuration surface: `format/` exposes `rd_req_en`, `uring_channel`, `srcid`, and `srcid_en`; `events/` enumerates UC-specific request/timing counters.
- Dependencies: reuses the generic HiSilicon framework for perf/IRQ/hotplug; ACPI only supplies device presence, not per-variant `dev_info`.
- Integration role: topology requires `sccl_id`, `ccl_id`, and `sub_id`; PMU name is `hisi_sccl%d_uc%d_%d`, and cleanup uses `devm_add_action_or_reset()` instead of a manual `.remove`.
- Risk: filter registers are global, so per-event filter programming is not isolated across concurrent events.
- Risk: the header extractor bug likely makes all `config1`-based filter parsing wrong here too, including the `srcid_en` dependency check.
- Risk: the v2 erratum workaround temporarily toggles the PMU global enable bit around counter writes; it is intentional but makes write semantics depend on wider PMU state.
- Study notes: `check_filter` is optional in the framework; UC is the clearest example of a concrete driver using it to reject impossible filter combinations.

## `sources/bpf-next/drivers/perf/hisilicon/hns3_pmu.c`
- Purpose: PCI PMU driver for HNS3 iEP hardware, exporting bandwidth, packet-rate, latency, and interrupt-rate measurements through perf.
- Important symbols: the huge event catalog, `struct hns3_pmu_event_attr`, filter-mode support bits, `hns3_pmu_select_filter_mode()`, `hns3_pmu_config_filter()`, and the related-event sharing logic.
- Hardware model: one hardware event exposes two coupled counters (`counter` and `ext_counter`); bit 16 in the exposed perf event selects which half userspace reads, while `hns3_pmu_get_real_event()` ignores that bit so paired events can share hardware.
- Configuration surface: sysfs has `events/`, `filtermode/`, `format/`, `cpumask`, `identifier`, BDF range, and hardware clock frequency; `config1` can encode port, TC, BDF, queue, interrupt, and global filter selection.
- Dependencies: PCI BAR2 MMIO, MSI IRQs, queue-ID validation through hardware request registers, CPU hotplug, and perf core APIs.
- Integration role: this is a self-contained PMU implementation, not built on the HiSilicon uncore framework; probe enables the PCI device, maps BAR2, allocates MSI, registers hotplug ownership, then registers the PMU.
- Risk: filter selection is subtle and encoded through `hwc->addr_filters` as a raw pointer to a static mode byte; it works, but it is non-obvious and easy to misuse in later edits.
- Risk: related-event sharing only happens within a perf group; the same underlying hardware event requested outside a group consumes another hardware slot even though the hardware counters are paired.
- Study notes: read `hns3_pmu_event_init()` together with `hns3_pmu_add()`; the init path precomputes filter mode and may temporarily use a hardware index for queue validation before final scheduling.

## `sources/bpf-next/drivers/perf/marvell_cn10k_ddr_pmu.c`
- Purpose: Marvell CN10K/Odyssey DDR subsystem PMU driver with 8 programmable counters plus 2 fixed freerun read/write counters.
- Important symbols: `struct cn10k_ddr_pmu`, `struct ddr_pmu_platform_data`, `struct ddr_pmu_ops`, `ddr_perf_get_event_bitmap()`, and the CN10K vs Odyssey overflow handlers.
- Configuration surface: `events/` differs between CN10K and Odyssey; `format/` exposes a single `event` field in `config`; `cpumask` reports the owning CPU.
- Dependencies: platform resources from OF or ACPI, perf core, CPU hotplug, and an `hrtimer` because overflow detection is polled rather than IRQ-driven.
- Integration role: match data selects register layout and overflow semantics; CN10K installs `pmu_enable/disable`, Odyssey does not and instead handles per-counter restart in its overflow path.
- Risk: `cn10k_ddr_pmu_timer_period()` uses `ms_to_ktime(poll_period_sec * USEC_PER_SEC)`, which is a unit mismatch; the comment says seconds, but the code converts as if the input were milliseconds, making the poll interval 1000x too long.
- Risk: `cn10k_ddr_perf_event_add()` increments `active_events`, starts the timer, and allocates a counter before validating the programmable event bitmap; if validation fails, state is not unwound.
- Risk: `cpuhp_state_add_instance_nocalls()` in probe is called without checking its return value.
- Study notes: this file is a good example of using `platform_data + ops` to share most logic across two similar but behaviorally different PMU blocks.

## `sources/bpf-next/drivers/perf/marvell_cn10k_tad_pmu.c`
- Purpose: Marvell CN10K LLC-TAD PMU driver that aggregates counts from multiple distributed TAD regions into one logical perf PMU.
- Important symbols: `struct tad_region`, `struct tad_pmu`, `TAD_PFC()`/`TAD_PRF()` register macros, and the v1/v2 event tables.
- Hardware model: each perf event uses one counter index across every mapped region; reads sum all regional `PFC` values, and start/stop writes `PRF[CNTSEL]` across all regions.
- Configuration surface: `events/` list differs for base vs Odyssey-like v2 hardware; `format/` is just `config:0-7`; `cpumask` reports the current owner CPU.
- Dependencies: platform properties `marvell,tad-page-size`, `marvell,tad-pmu-page-size`, and `marvell,tad-cnt`; perf core; hotplug migration only on CPU offline.
- Integration role: probe maps one MMIO window per TAD slice by stepping through a single resource, registers a dynamic hotplug state, and publishes a PMU named `tad`.
- Risk: `event_init` does not validate raw event values beyond PMU type and disabled/off state; arbitrary `config` values can be written straight into `PRF[CNTSEL]`.
- Risk: probe sets `region_cnt = tad_cnt` even if the `for` loop exits early because the resource range is exhausted, which would leave later read/write loops using uninitialized region bases.
- Risk: PMU name is a fixed literal `"tad"`; multiple instances would collide at perf registration time.
- Study notes: unlike the other Marvell PMUs here, this one has no overflow IRQ and no special per-event sysfs metadata beyond the static event catalog.

## `sources/bpf-next/drivers/perf/marvell_pem_pmu.c`
- Purpose: Marvell PEM (PCIe root complex) PMU driver exposing fixed free-running counters for inbound/outbound TLPs, DWORDs, inflight counts, reads, and ATS activity.
- Important symbols: `enum pem_events`, `eventid_to_offset_table[]`, `pem_perf_event_init/add/start/stop`, and the simple `readq_relaxed()`-based counter reads.
- Hardware model: there is no event programming; each event ID maps directly to a dedicated 64-bit counter offset, and perf just snapshots deltas.
- Configuration surface: `events/`, `format/event`, and `cpumask`; there is no per-event filter or identifier attribute.
- Dependencies: ACPI platform enumeration, perf core, and CPU hotplug for ownership migration.
- Integration role: probe maps a single MMIO resource, assigns the current CPU as owner, registers a hotplug instance, and then registers a perf PMU named from the resource base.
- Risk: `cpuhp_state_add_instance_nocalls()` in probe is not checked for failure before PMU registration.
- Risk: fixed counters mean no multiplexing or isolation; grouped events only validate PMU homogeneity, not any hardware scheduling constraint.
- Study notes: this is the simplest file in the set; it is useful as a baseline for understanding the minimum perf PMU plumbing when the hardware already exposes fixed free-running counters.

## `sources/bpf-next/drivers/perf/nvidia_t410_c2c_pmu.c`
- Purpose: NVIDIA Tegra410 C2C PMU driver for NVLINK/NVCLINK/NVDLINK fabrics, with peer-instance filtering and per-socket CPU ownership.
- Important symbols: `struct nv_c2c_pmu_data`, `struct nv_c2c_pmu`, `peer_insts[][]`, `get_filter_mask()`, `read_reg64_hilohi()`, and the per-peer attribute-group selection logic.
- Configuration surface: `format/` always exposes `event`; GPU-connected PMUs also expose `gpu_mask` in `config1`. sysfs includes `events/`, `identifier`, `peer`, `cpumask`, and `associated_cpus`.
- Dependencies: ACPI HID/UID, platform resources for one MMIO region per instance plus a broadcast region, NUMA/socket mapping via `cpu_to_node()`, and perf hotplug callbacks.
- Integration role: probe determines fabric type from ACPI match data, infers socket from ACPI UID, discovers whether the peer side is CPU/GPU/CXLMEM from firmware properties, maps all instances, and registers one PMU per socket/fabric.
- Counter model: cycle counts come from one instance because clocks are shared; all other events sum across instance bitmaps derived from `config1` or the default peer mask.
- Risk: `nv_c2c_pmu_start()` does not snapshot `prev_count`, so a newly started event can report counts accumulated before it was enabled unless the PMU was globally reset at the same moment.
- Risk: there is no per-event hardware programming beyond logical slot tracking; all counters are enabled/disabled globally, so event lifetime and counter lifetime are only loosely coupled.
- Study notes: `nv_c2c_pmu_init_filter()` is the key firmware-to-user ABI bridge; it decides both which sysfs groups exist and how `config1` masks are interpreted.

## `sources/bpf-next/drivers/perf/nvidia_t410_cmem_latency_pmu.c`
- Purpose: NVIDIA Tegra410 CPU memory latency PMU driver that aggregates per-memory-controller request and cumulative-outstanding counters across 14 instances.
- Important symbols: `CMEM_LAT_*` registers, `read_counter_fn[]`, `cmem_lat_pmu_enable/disable`, and the per-socket CPU ownership model mirroring the C2C driver.
- Configuration surface: `format/event`, `events/` (`cycles`, `rd_req`, `rd_cum_outs`), `identifier`, `cpumask`, and `associated_cpus`.
- Dependencies: ACPI UID/HID, one MMIO resource per instance plus a broadcast region, perf core, and dynamic cpuhotplug state.
- Integration role: probe derives the socket from ACPI UID, maps 14 instance windows plus one broadcast window, computes associated CPUs from `cpu_to_node()`, clears hardware counters once, then registers the PMU.
- Counter model: cycle count is read from instance 0 only; request/AOR counts sum MC0/MC1/MC2 across all instances, with overflow warnings emitted from status bits.
- Risk: `cmem_lat_pmu_start()` only clears software state and does not snapshot current hardware counts, so first reads may include counts that happened before the event logically started.
- Risk: status overflow bits are only warned on during reads and only cleared through the global `CMEM_LAT_CTRL_CLR` path, so overflow indications may be sticky and noisy.
- Study notes: the structure and hotplug model are very close to the NVIDIA C2C driver; the main difference is that this PMU has no peer filtering and uses a global clear-on-disable path.

## `sources/bpf-next/drivers/perf/qcom_l2_pmu.c`
- Purpose: Qualcomm Kryo L2 cache PMU driver that aggregates one perf PMU over multiple per-cluster hardware PMUs and enforces the L2 event-group exclusivity rules.
- Important symbols: `struct l2cache_pmu`, `struct cluster_pmu`, `L2_EVT_CODE/GROUP`, `l2_cache_get_event_idx()`, `cluster_pmu_set_resr()`, and `l2_cache_handle_irq()`.
- Hardware model: generic events are encoded as `0xCCG` where `CC` is the event code and `G` is the group; only one event per group may be active in a cluster. The cycle counter is separate and uses `L2CYCLE_CTR_RAW_CODE`.
- Dependencies: Kryo indirect L2 accessors from `soc/qcom/kryo-l2-accessors.h`, ACPI child devices per cluster, per-cluster IRQs, cpuhotplug, and perf core.
- Integration role: the parent platform device registers one logical PMU, while child devices supply cluster IDs and IRQs; per-CPU state maps each CPU to a cluster and chooses one online CPU per cluster to own perf context and IRQ affinity.
- Configuration surface: `format/` exposes `l2_code`, `l2_group`, and `event`; `events/` contains a small named catalog; `cpumask` reports the current owner CPUs across clusters.
- Risk: `l2_cache_associate_cpu_with_cluster()` derives the target cluster from `read_cpuid_mpidr()` on the current executing CPU, not explicitly from the `cpu` argument, so correctness depends on hotplug callbacks running on the target CPU.
- Risk: group validation enforces column exclusion but does not pre-check total free counters across the cluster; overcommit is deferred to `add()` returning `-EAGAIN`.
- Study notes: this file is the richest example of an aggregate PMU managing multiple hardware PMUs behind one perf device; the split between aggregate and cluster-level state is the main design idea to follow.
