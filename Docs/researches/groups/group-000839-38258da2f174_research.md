## `sources/bpf-next/arch/powerpc/perf/hv-24x7.c`
- Purpose: implements the `hv_24x7` perf PMU backed by hypervisor `H_GET_24X7_DATA` / `H_GET_24X7_CATALOG_PAGE`, exposing catalog-derived events and interface metadata through sysfs.
- Important symbols/config: `interface_version` selects v1 vs v2 protocol from PVR; `aggregate_result_elements` handles POWER9 SMT8 aggregation; `hv_24x7_cpumask` tracks the CPU hosting PMU context; `EVENT_DEFINE_RANGE_FORMAT(...)` defines perf attr bitfields for `domain/core/chip/vcpu/offset/lpar`.
- Dependencies: uses `hv-24x7.h` request/result layouts, catalog/domain headers, `hv_perf_caps_get()` from `hv-common.c`, RTAS/PAPR sysparm APIs, per-CPU aligned request/result buffers, and perf PMU transaction hooks.
- Integration role: boot-time `hv_24x7_init()` validates virtualization/caps, builds dynamic event sysfs groups from the firmware catalog, registers CPU hotplug migration, and wires read batching via `start_txn`/`commit_txn`.
- Risks: heavy trust boundary with firmware data; catalog parsing is defensive but complex, with many bounds/length checks and duplicate-name handling; resource cleanup on partial init failure is uneven in places; event semantics differ across interface versions and domains.
- Study notes: key paths are catalog ingestion (`create_events_from_catalog()`), request assembly (`add_event_to_24x7_request()`), result parsing/aggregation (`get_count_from_result()`), and perf lifecycle validation (`h_24x7_event_init()`).

## `sources/bpf-next/arch/powerpc/perf/hv-24x7.h`
- Purpose: ABI/header for 24x7 hypervisor PMU requests and results.
- Important symbols/config: `enum hv_perf_domains` is generated from `hv-24x7-domains.h`; `H24x7_REQUEST_SIZE(iface_version)` switches request width between v1 and v2.
- Dependencies: consumed by `hv-24x7.c`; uses packed big-endian fields matching hypervisor wire format.
- Integration role: defines `hv_24x7_request_buffer`, per-result element layouts for v1/v2, and the top-level `hv_24x7_data_result_buffer` that `plpar_hcall_norets()` fills.
- Risks: packed variable-length structs and version-dependent element offsets make mis-parsing easy if callers do not branch on `interface_version`.
- Study notes: the main version delta is added thread-group fields in v2 and the shifted `element_data` location in `hv_24x7_result_element_v2`.

## `sources/bpf-next/arch/powerpc/perf/hv-common.c`
- Purpose: shared helper to query hypervisor PMU capability bits via `H_GET_PERF_COUNTER_INFO`.
- Important symbols/config: `hv_perf_caps_get()` builds a packed request/response buffer containing `hv_get_perf_counter_info_params` and `hv_gpci_system_performance_capabilities`.
- Dependencies: depends on `hv-gpci.h` request definitions/macros, `hv-common.h` capability struct, and `plpar_hcall_norets()`.
- Integration role: central capability probe used by both `hv-24x7` and `hv-gpci` init and event validation paths.
- Risks: assumes returned structure layout matches the generated `hv-gpci` definitions; failure is passed through as raw hcall status.
- Study notes: capability decoding only exposes a small normalized subset: version, privileged collection, `ga`, `expanded`, `lab`.

## `sources/bpf-next/arch/powerpc/perf/hv-common.h`
- Purpose: shared declarations/macros for hypervisor-backed perf PMUs.
- Important symbols/config: `struct hv_perf_caps`; `EVENT_DEFINE_RANGE_FORMAT` and `EVENT_DEFINE_RANGE` generate both sysfs `format` attributes and accessors like `event_get_<field>()`.
- Dependencies: uses perf attr layout conventions and is included by both `hv-24x7.c` and `hv-gpci.c`.
- Integration role: removes duplicated bitfield boilerplate for perf raw event encoding.
- Risks: generated accessors assume fields fit in `u64` and rely on `BUILD_BUG_ON` for bit-range sanity only.
- Study notes: `EVENT_DEFINE_RANGE_FORMAT_LITE` is for aliases that need sysfs exposure without accessor functions.

## `sources/bpf-next/arch/powerpc/perf/hv-gpci-requests.h`
- Purpose: declarative source file for hypervisor GPCI request schemas and exposed counters.
- Important symbols/config: each block defines `REQUEST_NAME`, numeric request id, and `REQUEST_IDX_KIND`, then uses `REQUEST(...)` with `__field/__count/__array`; gated `ENABLE_EVENTS_COUNTERINFO_V6` sections control older event exposure.
- Dependencies: consumed by the req-gen framework via `req-gen/_begin.h` / `_end.h` and later by `hv-gpci.h`.
- Integration role: acts as the source of truth for generated event metadata, request structs, and sysfs event strings for `hv_gpci`.
- Risks: comments note spec ambiguity (`system_tlbie_count_and_time` offset FIXME) and version skew; mistakes here propagate into generated ABI-facing code.
- Study notes: request `0x40` (`system_performance_capabilities`) is especially important because `hv-common.c` uses it for capability probing.

## `sources/bpf-next/arch/powerpc/perf/hv-gpci.c`
- Purpose: implements the `hv_gpci` perf PMU on top of `H_GET_PERF_COUNTER_INFO`, plus sysfs accessors for several raw hypervisor “system information” tables.
- Important symbols/config: perf attr bitfields encode `request`, `starting_index`, `secondary_index`, `counter_info_version`, `length`, `offset`; `interface_attrs[]` is partially populated dynamically for Power10+ sysinfo files.
- Dependencies: relies on req-gen output from `hv-gpci.h`, `hv_perf_caps_get()`, per-CPU request buffer `hv_gpci_reqb`, and raw hcall return semantics (`H_PARAMETER`, `H_AUTHORITY`).
- Integration role: registers the PMU, selects event lists based on hypervisor-reported `counter_info_version_out`, and exposes both perf counters and diagnostic sysfs dumps.
- Risks: sysinfo readers manually parse opaque returned byte arrays and pagination state from partially returned buffers; several show functions duplicate continuation logic and are easy to get wrong; one hotplug state name string contains `hv_gcpi` typo in the label only.
- Study notes: separate the simple counter path (`single_gpci_request()` / `h_gpci_event_init()`) from the much more ad hoc sysinfo dump path (`processor_*_show`, `affinity_domain_*_show`).

## `sources/bpf-next/arch/powerpc/perf/hv-gpci.h`
- Purpose: generated-interface wrapper for the GPCI PMU.
- Important symbols/config: defines `COUNTER_INFO_VERSION_CURRENT`, capability mask bits, then includes `req-gen/perf.h` with `REQUEST_FILE`, `NAME_LOWER`, `NAME_UPPER`, and `ENABLE_EVENTS_COUNTERINFO_V6`.
- Dependencies: depends on the req-gen framework and `hv-gpci-requests.h`.
- Integration role: produces the generated types, assertions, event attribute arrays, and helper constants consumed by `hv-gpci.c` and `hv-common.c`.
- Risks: generated API shape is hidden here; changes to the generator contract can silently affect all consumers.
- Study notes: this header is the bridge between the declarative request list and concrete C symbols like `hv_gpci_event_attrs`.

## `sources/bpf-next/arch/powerpc/perf/imc-pmu.c`
- Purpose: large multi-domain PMU implementation for In-Memory Collection counters across nest, core, thread, and trace modes.
- Important symbols/config: global/per-domain refcounts (`nest_imc_refc`, `core_imc_refc`, `trace_imc_refc`, `imc_global_refc`), per-CPU memory backing (`thread_imc_mem`, `trace_imc_mem`), device-tree event ingestion (`update_events_in_group()`), and different PMU op tables selected by `update_pmu_ops()`.
- Dependencies: relies on OPAL IMC calls, device tree properties, CPU hotplug, per-core/thread topology helpers, and `struct imc_pmu` / `imc_mem_info` definitions from external headers.
- Integration role: dynamically creates PMU event sysfs attributes from firmware/device tree data, allocates backing memory for hardware to write into, manages enable/disable via OPAL, and arbitrates mutually exclusive IMC modes.
- Risks: very stateful code with multiple shared refcounts, CPU-hotplug migration, and mode exclusivity; several paths depend on current CPU/thread/core identity and can fail awkwardly during hotplug; cleanup is fragmented and assumes certain registration order.
- Study notes: understand it by domain: nest/core are counting PMUs with OPAL-managed memory, thread uses LDBAR updates per CPU, trace turns memory records into perf samples via `dump_trace_imc_data()`.

## `sources/bpf-next/arch/powerpc/perf/internal.h`
- Purpose: internal init prototypes for architecture-specific PMU registration.
- Important symbols/config: declarations for `init_power{5,5p,6,7,8,9,10,11}_pmu()`, `init_ppc970_pmu()`, `init_generic_compat_pmu()`.
- Dependencies: included by PMU-common code elsewhere in this subsystem.
- Integration role: provides the static init surface for CPU/PVR-specific PMU selection.
- Risks: none in this file; it is purely declarative.
- Study notes: useful as the index of supported PowerPC PMU backends in this directory.

## `sources/bpf-next/arch/powerpc/perf/isa207-common.c`
- Purpose: common constraint solving, MMCR programming, and sampled-memory metadata decoding for ISA 2.07+ PMUs (POWER8/9/10 lineage).
- Important symbols/config: exported helpers `isa207_get_constraint()`, `isa207_compute_mmcr()`, `isa207_get_alternatives()`, `isa207_get_mem_data_src()`, `isa207_get_mem_weight()`, and `isa3XX_check_attr_config()`.
- Dependencies: heavily uses macros from `isa207-common.h`, CPU feature checks, MMCR/MMCRA/SIER SPR access, and perf memory sample encodings.
- Integration role: backend logic shared by chip-specific PMUs such as POWER10; converts raw perf attr event encodings into schedulable PMC/MMCR assignments and sample annotations.
- Risks: architecture-version branching is dense and subtle, especially for threshold encoding, SDAR mode, and memory-source decoding; mistakes here would misprogram hardware globally across multiple PMUs.
- Study notes: the two main themes are constraint synthesis for group scheduling and MMCR register construction from raw event fields.

## `sources/bpf-next/arch/powerpc/perf/isa207-common.h`
- Purpose: constants, bitfield definitions, constraint encodings, and prototypes for ISA 2.07+ PMU support.
- Important symbols/config: raw event layout macros (`EVENT_*`, `p9_*`, `p10_*`), constraint-field macros (`CNST_*`), MMCR/MMCRA bit helpers, SIER/SIER2 extraction macros, and exported helper prototypes.
- Dependencies: shared by generic and chip-specific PMU implementations like `power10-pmu.c`.
- Integration role: this is the encoding contract between user-visible raw event bits and scheduler/MMCR programming logic.
- Risks: very high leverage header; a wrong shift/mask here corrupts validation, scheduling, and register programming across architectures.
- Study notes: read alongside `isa207-common.c`; the comment blocks describing raw-event and constraint layouts are the key reference.

## `sources/bpf-next/arch/powerpc/perf/kvm-hv-pmu.c`
- Purpose: module PMU exposing host-wide nested-KVM-HV statistics as perf events.
- Important symbols/config: event ids `KVMPPC_EVENT_*`, global `l0_stats`, guest-state buffer machinery (`gsm_l0_stats`, `gsb_l0_stats`, `gsp_l0_stats`), and PMU name `kvm-hv`.
- Dependencies: depends on KVM PPC guest-state-buffer APIs (`kvmppc_gsm_*`, `kvmppc_gsb_*`, `kvmppc_gse_*`), nestedv2 detection, and perf software-context PMU support.
- Integration role: registers only when `kvmhv_is_nestedv2()` is true, polls L0 host stats on read/add/del, and exports simple `event=0xNN` sysfs aliases.
- Risks: single global stats buffer protected by a spinlock means all event reads serialize; values are polling-based, not interrupt-driven; hostwide protocol correctness depends on guest-state-buffer helpers not shown here.
- Study notes: the core flow is `kvmppc_pmu_event_update()` -> `kvmppc_update_l0_stats()` -> parse/update `l0_stats` -> delta into perf counters.

## `sources/bpf-next/arch/powerpc/perf/mpc7450-pmu.c`
- Purpose: PMU backend for MPC7450-family processors.
- Important symbols/config: event classification (`mpc7450_classify_event()`), threshold handling (`mpc7450_threshold_use()`), constraint tables (`pmcbits`, `classbits`), alternative event table, and `struct power_pmu mpc7450_pmu`.
- Dependencies: plugs into the generic PowerPC `power_pmu` framework and MMCR register model.
- Integration role: validates raw event encodings, allocates PMCs under family-specific constraints, computes MMCR0/1/2 values, and supplies generic/cache event mappings for perf’s generic APIs.
- Risks: small but architecture-specific constraint solver; threshold bits share MMCR state, so incompatible grouped events can be invalid even if individual events are valid.
- Study notes: classification into “any PMC / restricted sets / fixed PMC” drives most of the scheduling logic.

## `sources/bpf-next/arch/powerpc/perf/perf_regs.c`
- Purpose: maps PowerPC `pt_regs` and PMU SPR state into perf sample register accessors.
- Important symbols/config: `PERF_REG_EXTENDED_MASK`, `pt_regs_offset[]`, `perf_reg_value()`, `perf_reg_validate()`, and `get_ext_regs_value()` for PMC/MMCR/SIAR/SDAR/SIERx.
- Dependencies: uses `struct pt_regs`, perf register ABI constants, PMU helper `get_pmcs_ext_regs()`, and SPR accessors.
- Integration role: enables perf sampled register capture, including architecture-specific extended PMU registers when supported.
- Risks: `PERF_REG_POWERPC_SIER` and `PERF_REG_POWERPC_MMCRA` are multiplexed through saved `dar`/`dsisr` slots in `pt_regs_offset[]`; correctness depends on the interrupt path having saved those values as documented elsewhere.
- Study notes: POWER10/31 support is activated by setting `PERF_REG_EXTENDED_MASK` in the PMU init path, not here.

## `sources/bpf-next/arch/powerpc/perf/power10-events-list.h`
- Purpose: declarative list of selected POWER10 event codes used by `power10-pmu.c`.
- Important symbols/config: `EVENT(name, code)` invocations define generic/core/cache/TLB/branch events and special `MEM_LOADS` / `MEM_STORES` encodings with marked-sampling threshold fields baked in.
- Dependencies: included by `power10-pmu.c` after redefining `EVENT`.
- Integration role: centralizes numeric raw event values used for generic perf aliases and cache-event tables.
- Risks: comments indicate some events are carefully finish-gated or load/store-mode-specific; misuse outside the intended PMU format would be easy.
- Study notes: `PM_CYC_ALT` and `PM_INST_CMPL_ALT` exist specifically to seed alternative-event handling.

## `sources/bpf-next/arch/powerpc/perf/power10-pmu.c`
- Purpose: POWER10/POWER11 PMU backend built on ISA207 common helpers, with POWER10-specific raw format/sysfs metadata and BHRB handling.
- Important symbols/config: event enums from `power10-events-list.h`, alternative table, DD1 vs later event/group arrays, raw format attributes including `radix_scope` and `config1:thresh_cmp`, `power10_bhrb_filter_map()`, and `struct power_pmu power10_pmu`.
- Dependencies: depends on `isa207-common.*`, perf generic/cache event macros, PVR inspection, MMCRA/MMCR feature bits, and extended-reg support via `PERF_REG_EXTENDED_MASK`.
- Integration role: selects the right generic/cache/sysfs view for POWER10 DD1 vs newer steppings, registers the PMU, enables EBB exposure to userspace, and clones itself for POWER11 with minimal changes.
- Risks: duplicated DD1/non-DD1 tables must stay aligned; raw event encoding is dense and easy to misuse; POWER11 currently inherits POWER10 behavior wholesale except name/PVR gate.
- Study notes: the main customization over `isa207-common` is event cataloging and BHRB filter translation, not low-level constraint solving.

## `sources/bpf-next/arch/powerpc/perf/power5+-pmu.c`
- Purpose: PMU backend for POWER5+ / POWER5++ processors.
- Important symbols/config: complex event-bus encoding macros, constraint generator `power5p_get_constraint()`, alternative selection including limited-PMC filtering, marked-instruction detection, and MMCR builder `power5p_compute_mmcr()`.
- Dependencies: integrates with `struct power_pmu`, POWER5-family MMCR layout, and generic perf event/cache abstractions.
- Integration role: handles this generation’s event-bus muxing, PMC assignment, marked-event MMCRA enablement, and generic/cache event alias exposure.
- Risks: event alternatives are policy-sensitive (`PPMU_ONLY_COUNT_RUN`, `PPMU_LIMITED_PMC_*` flags); bus-byte/unit mux logic is intricate and tightly coupled to hardware quirks.
- Study notes: compared with POWER5, this version adds richer alternative decoding and explicit handling for limited PMC5/6 events.

## `sources/bpf-next/arch/powerpc/perf/power5-pmu.c`
- Purpose: PMU backend for original POWER5 processors.
- Important symbols/config: similar structure to POWER5+ but with different constraint layout, PMC group balancing (`PMC1/2` vs `PMC3/4`), marked-instruction detection, and `power5_compute_mmcr()`.
- Dependencies: uses the same `power_pmu` integration model and POWER5-specific MMCR/MMCRA semantics.
- Integration role: validates POWER5 raw event encodings, resolves event-bus and PMC-group constraints, computes MMCR state, and exports generic/cache mappings.
- Risks: grouped PMC1/2 vs PMC3/4 constraints are stricter than later chips; marked-event detection relies on hard-coded decode tables and byte-lane masks.
- Study notes: best read against `power5+-pmu.c`; the structure is parallel, but the constraint model and some alternatives differ materially.
