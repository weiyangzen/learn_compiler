## `sources/bpf-next/drivers/remoteproc/ti_k3_r5_remoteproc.c`
- Purpose: TI K3 R5F cluster remoteproc driver. It models cluster-wide execution modes (`SPLIT`, `LOCKSTEP`, `SINGLECPU`, `SINGLECORE`), manages reset/power sequencing through TI-SCI, and exposes one or two `struct rproc` instances depending on mode.
- Important symbols: `struct k3_r5_soc_data`, `struct k3_r5_cluster`, `struct k3_r5_core`; mode-sensitive helpers like `k3_r5_split_release/reset()`, `k3_r5_lockstep_release/reset()`, `k3_r5_rproc_prepare/unprepare/start/stop()`, `k3_r5_rproc_configure()`, and `k3_r5_rproc_configure_mode()`. `k3_r5_rproc_da_to_va()` extends address translation to SRAM plus common TCM/DDR handling.
- Dependencies/config: heavy use of TI-SCI (`ti_sci_proc_*`, `dev_ops.get_device/put_device`), common K3 remoteproc helpers (`k3_rproc_*`, reserved memory, mailbox), reset controller API, and DT properties such as `ti,cluster-mode`, `ti,sci-dev-id`, `ti,sci-proc-ids`, `ti,atcm-enable`, `ti,btcm-enable`, `ti,loczrama`, `sram`. SoC match data drives TCM sizing/autoinit and mode support.
- Integration role: `probe()` populates child core devices, builds a cluster list, initializes each core’s TCM/SRAM mappings, requests TI-SCI processor control, detects IPC-only vs remoteproc mode, configures cluster/core boot flags, and registers remoteproc devices. Lockstep/single-CPU/single-core modes intentionally expose only one rproc.
- Risks/study notes: sequencing is subtle and stateful. Core0/core1 ordering is enforced with wait queues and 2s timeouts; failures can surface as `-EPERM`. IPC-only mode mutates `rproc->ops` at runtime and trusts firmware-reported state. TCM device-address placement still has a TODO and assumes only two placements (`0` and `0x41010000`). Error unwind paths in split mode are nontrivial and worth tracing carefully when studying attach/detach failures.

## `sources/bpf-next/drivers/remoteproc/ti_sci_proc.h`
- Purpose: thin helper layer wrapping TI-SCI processor-control operations for remoteproc consumers.
- Important symbols: `struct ti_sci_proc` stores TI-SCI handle, proc ops, device, processor ID, and host ID. Inline helpers cover discovery (`ti_sci_proc_of_get_tsp()`), lifecycle (`request`, `release`, `handover`), configuration (`set_config`, `set_control`), and status reads (`get_status`).
- Dependencies/config: depends on `linux/soc/ti/ti_sci_protocol.h` and DT property `ti,sci-proc-ids` with two cells: processor ID and host ID.
- Integration role: acts as the abstraction used by TI remoteproc drivers like `ti_k3_r5_remoteproc.c` so they do not call raw TI-SCI proc ops directly.
- Risks/study notes: logic is intentionally minimal; failures are mostly propagated with logging. The header assumes the DT tuple is present and correct, so bad firmware data becomes early probe failure.

## `sources/bpf-next/drivers/remoteproc/wkup_m3_rproc.c`
- Purpose: remoteproc driver for TI AMx3 wakeup M3. It is much simpler than the R5 drivers: start/stop is basically reset deassert/assert, and firmware memory exposure is limited to two internal regions.
- Important symbols: `struct wkup_m3_mem`, `struct wkup_m3_rproc`, `wkup_m3_rproc_start/stop()`, `wkup_m3_rproc_da_to_va()`, and `wkup_m3_rproc_probe()`. `WKUPM3_MEM_MAX` is fixed at two regions: `"umem"` then `"dmem"`.
- Dependencies/config: DT provides `ti,pm-firmware` and named MMIO resources `umem`/`dmem`; optional reset controller `"rstctrl"` or legacy platform data callbacks (`assert_reset`, `deassert_reset`, `reset_name`). Runtime PM is required during probe.
- Integration role: allocates one read-only, non-autoboot `rproc`, maps the memory windows, computes device addresses relative to `umem`, and registers the processor with remoteproc.
- Risks/study notes: fallback to platform data shows this driver still spans old and new integration styles. Device-address calculation depends on `umem` being processed first. `sysfs_read_only = true` suggests intended control is constrained, likely because this processor is tightly coupled to PM/firmware behavior.

## `sources/bpf-next/drivers/remoteproc/xlnx_r5_remoteproc.c`
- Purpose: Xilinx/ZynqMP/Versal R5 remoteproc cluster driver. It handles split/lockstep RPU modes, TCM/SRAM carveouts, mailbox/IPI signaling, and attach-to-preloaded-firmware flow.
- Important symbols: `enum zynqmp_r5_cluster_mode`, `struct mem_bank_data`, `struct zynqmp_r5_core`, `struct zynqmp_r5_cluster`, mailbox helpers (`zynqmp_r5_setup_mbox`, RX callback, kick path), TCM/reserved-memory setup (`add_tcm_banks`, `add_mem_regions_carveout`, `add_sram_carveouts`), and remoteproc ops including attach/detach plus ELF parsing.
- Dependencies/config: uses ZynqMP firmware PM APIs (`zynqmp_pm_*`), mailbox/IPI framework, reserved-memory DT entries, `power-domains`, optional `sram`, optional `xlnx,cluster-mode` and `xlnx,tcm-mode`. Older DTs are supported via hardcoded TCM bank tables.
- Integration role: per child core, it allocates a standalone `rproc`, optionally marks it `RPROC_DETACHED` if a resource table is already present in memory, then cluster init configures RPU mode and TCM layout via firmware. Monitoring IPC relies on scanning all registered notify IDs after mailbox IRQ.
- Risks/study notes: the driver mixes modern DT-driven discovery with compatibility hardcoding. `zynqmp_r5_get_rsc_table_va()` maps a metadata structure from reserved memory and trusts remote-filled addresses after only magic/version checks. Lockstep mode ignores the second DT child if present. TCM power-domain acquisition/release is central to correctness and is split across prepare/unprepare.

## `sources/bpf-next/drivers/resctrl/Kconfig`
- Purpose: Kconfig surface for the Arm64 MPAM driver and its optional resctrl/KUnit pieces.
- Important symbols/config: `ARM64_MPAM_DRIVER` gates the driver, depends on `ARM64 && ARM64_MPAM`, and selects `ACPI_MPAM` on ACPI systems. `ARM64_MPAM_DRIVER_DEBUG` adds debug logging. `MPAM_KUNIT_TEST` enables unit tests when KUnit is on. `ARM64_MPAM_RESCTRL_FS` is an internal bool defaulted on when both MPAM and `RESCTRL_FS` are enabled.
- Integration role: ties the MPAM device driver into ACPI firmware discovery and optionally into resctrl.
- Risks/study notes: `ARM64_MPAM_RESCTRL_FS` is hidden but force-selects `RESCTRL_RMID_DEPENDS_ON_CLOSID` and `RESCTRL_ASSIGN_FIXED`, so enabling MPAM subtly reshapes resctrl behavior.

## `sources/bpf-next/drivers/resctrl/Makefile`
- Purpose: build rules for the MPAM driver.
- Important symbols/config: `mpam.o` is composed from `mpam_devices.o` and optionally `mpam_resctrl.o` when `CONFIG_ARM64_MPAM_RESCTRL_FS` is set. `CONFIG_ARM64_MPAM_DRIVER_DEBUG` adds `-DDEBUG`.
- Integration role: keeps the resctrl bridge optional while packaging everything as one module/object family.
- Risks/study notes: no special tooling here; the main point is that `mpam_resctrl.c` is compiled conditionally even though common headers expose stubs for the disabled case.

## `sources/bpf-next/drivers/resctrl/mpam_devices.c`
- Purpose: core MPAM MSC/RIS discovery, feature probing, configuration programming, monitor reads, IRQ/error handling, CPU hotplug integration, and global enable/disable state machine.
- Important symbols: the hierarchy `mpam_class -> mpam_component -> mpam_vmsc -> mpam_msc_ris` models shared controls across hardware blocks; `mpam_msc` represents one hardware MSC. Key flows are `mpam_msc_hw_probe()`, `mpam_ris_hw_probe()`, `mpam_enable_once()`, `mpam_disable()`, `mpam_apply_config()`, `mpam_msmon_read()`, and hotplug callbacks. Quirk support is explicit for NVIDIA T241 and ARM CMN-650.
- Dependencies/config: ACPI MPAM resource parsing, CPU/cache/NUMA topology helpers, SRCU for mostly-read lists, per-CPU IRQs, `smp_call_on_cpu()` to access MSCs from accessible CPUs, and optional resctrl handoff via `mpam_resctrl_*()`.
- Integration role: this file is the authoritative MPAM runtime. Firmware/ACPI creates MSC platform devices; this driver probes them, discovers register capabilities, merges them into cross-system abstractions, allocates per-PARTID config arrays, and enables resctrl only after all reachable MSCs are probed and IRQ-safe.
- Risks/study notes: concurrency is the hard part. The code combines SRCU, multiple mutexes, raw spinlocks, CPU hotplug, workqueues, and remote CPU calls. Error IRQs are treated as software bugs and trigger full teardown. Feature-merging rules distinguish aliasing resources from truly separate ones; understanding `__props_mismatch()` is key to understanding what resctrl can safely expose. There are a few suspicious details worth reading closely, especially config write/reset paths and monitor NRDY/overflow handling.

## `sources/bpf-next/drivers/resctrl/mpam_internal.h`
- Purpose: private data model, feature/quirk enums, helper APIs, and MPAM register/bitfield definitions shared by the MPAM driver sources.
- Important symbols: `struct mpam_msc`, `mpam_class`, `mpam_component`, `mpam_vmsc`, `mpam_msc_ris`, `mpam_props`, `mpam_config`, `msmon_mbwu_state`, and `mpam_resctrl_*` wrappers. `mpam_is_enabled()` is a static-branch gate. The header also defines monitor feature bits, quirk bits, and the full MMIO register layout/macros used by `mpam_devices.c`.
- Dependencies/config: architecture support comes from `linux/arm_mpam.h` and `asm/mpam.h`; resctrl-facing types are conditionally active behind `CONFIG_RESCTRL_FS`.
- Integration role: this is the ABI inside the driver subtree. `mpam_devices.c` fills these structures; `mpam_resctrl.c` consumes them.
- Risks/study notes: several invariants live only in comments here, especially lock ordering and which fields become immutable after enable. The packed-vs-nonpacked `mpam_props` behavior exists specifically to keep KUnit sanitization tests meaningful.

## `sources/bpf-next/drivers/resctrl/mpam_resctrl.c`
- Purpose: adapts MPAM classes/components into the generic Linux resctrl filesystem model, despite resctrl’s Intel-shaped assumptions.
- Important symbols: `mpam_resctrl_controls[]` maps MPAM classes to resctrl resources (`L2`, `L3`, `MBA`); `mpam_resctrl_counters[]` maps MPAM monitor-capable classes to resctrl events. Core flows are `mpam_resctrl_setup()`, `mpam_resctrl_control_init()`, `mpam_resctrl_monitor_init()`, `mpam_resctrl_online_cpu()/offline_cpu()`, `resctrl_arch_update_one()`, and CDP emulation helpers.
- Dependencies/config: depends on cacheinfo topology, resctrl core APIs, MPAM task/CPU register helpers from `asm/mpam.h`, and the class/component topology built by `mpam_devices.c`.
- Integration role: selects which MPAM classes are safe to expose as cache partitioning, MBA, and occupancy counters; builds synthetic resctrl domains; translates closid/rmid into MPAM PARTID/PMG; and emulates CDP by assigning separate I/D PARTIDs.
- Risks/study notes: the file repeatedly works around resctrl’s assumption that monitoring lives on L3. Topology validation (`topology_matches_l3()`, `traffic_matches_l3()`) is central to deciding whether non-L3 MPAM resources can be exposed safely. CDP emulation is explicitly warned as risky/expert-only because it globally changes task/CPU MPAM defaults and can consume PARTID space aggressively.

## `sources/bpf-next/drivers/resctrl/test_mpam_devices.c`
- Purpose: KUnit coverage for selected MPAM device-layer helpers and feature-merging logic.
- Important symbols: `test__props_mismatch()` validates sanitization of `mpam_props`; `test_mpam_enable_merge_features()` exercises many hierarchy/feature merge scenarios using fake class/component/vMSC/RIS graphs; `test_mpam_reset_msc_bitmap()` checks bitmap reset writes for widths crossing 32-bit boundaries.
- Dependencies/config: only built when `CONFIG_MPAM_KUNIT_TEST` is enabled, and is included directly into `mpam_devices.c`, so it can reach static internals.
- Integration role: guards subtle correctness properties that are easy to break during refactors, especially feature compatibility merging and MMIO bitmap programming.
- Risks/study notes: tests are narrowly targeted rather than end-to-end. They are useful for understanding intended semantics of aliasing vs non-aliasing feature merges, which is otherwise buried in the driver logic.
