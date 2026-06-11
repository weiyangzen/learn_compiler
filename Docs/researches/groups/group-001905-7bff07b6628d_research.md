## `sources/bpf-next/drivers/hwtracing/intel_th/core.c`
- Core Intel Trace Hub bus/controller layer. Defines `intel_th_bus`, device matching/probe/remove, subdevice enumeration, character-device front door for output nodes, IRQ fanout, and exported lifecycle helpers like `intel_th_alloc()`, `intel_th_free()`, `intel_th_trace_*()`, and `intel_th_set_output()`.
- Important symbols: global `host_mode` module param; `intel_th_subdevices[]` manifest for GTH/MSC/STH/PTI/LPP/DCIH; `intel_th_output_enable()` dynamically instantiates output children; `intel_th_output_activate()/deactivate()` wrap runtime PM, module refs, and controller callbacks.
- Dependencies/integration: depends on `intel_th.h` contracts and per-subdriver callbacks (`assign`, `prepare`, `enable`, `disable`, `activate`, `fops`); PCI/platform frontends call `intel_th_alloc()`, while GTH/MSC/PTI/STH drivers register on the private `intel_th` bus.
- Risks/study notes: removal path mutates `th->thdev[]` in-place and assumes careful ordering around hub/output teardown; probe/remove rely on `-EPROBE_DEFER` until hub driver is bound; runtime-PM state juggling is subtle and worth tracing alongside output assignment rules (`GTH_NONE` counts as assigned).

## `sources/bpf-next/drivers/hwtracing/intel_th/debug.c`
- Minimal debugfs bootstrap for Intel TH: creates/removes top-level `debugfs` dir `intel_th`.
- Important symbol: global `struct dentry *intel_th_dbg`.
- Integration/risk: only active when `CONFIG_INTEL_TH_DEBUG` exposes declarations; failure is intentionally non-fatal and collapses to `NULL`.

## `sources/bpf-next/drivers/hwtracing/intel_th/debug.h`
- Compile-time wrapper for Intel TH debug helpers.
- Important configuration: `CONFIG_INTEL_TH_DEBUG` gates real declarations vs no-op inline stubs.
- Study note: callers can unconditionally invoke `intel_th_debug_init()/done()` without `#ifdef` clutter.

## `sources/bpf-next/drivers/hwtracing/intel_th/gth.c`
- Driver for the Global Trace Hub switch device. Owns output-port programming, master-to-port routing, trace start/stop/switch sequences, host-mode detection, and sysfs for `outputs/*` and `masters/*`.
- Important symbols: `struct gth_device`, `struct gth_output`; low-level register helpers `gth_output_set/get`, `gth_smcfreq_set/get`, `gth_master_set`; switch ops `intel_th_gth_assign/unassign/prepare/enable/disable/trig_switch/set_output`.
- Dependencies/integration: consumes resources from core-created `gth` subdevice; calls back into core via `intel_th_output_enable()` to instantiate matching outputs; uses `intel_th_output` descriptors and capability flags from `intel_th_drvdata`.
- Risks/study notes: port/master state is software-shadowed under `gth_lock` and must stay coherent with hardware writes; `intel_th_gth_reset()` bails out if `SCRPD_DEBUGGER_IN_USE`, flipping to host mode; sysfs allows direct register mutation, so PM + lock coverage matters.

## `sources/bpf-next/drivers/hwtracing/intel_th/gth.h`
- Register/bitfield definitions for GTH, TSCU, and CTS blocks plus output-parameter enum used by GTH sysfs plumbing.
- Important symbols: `enum intel_th_output_parm`, `REG_GTH_*`, `REG_CTS_*`, wait-loop constants, CTS/TSCU bits.
- Study note: this is the ABI map for `gth.c`; understanding `TH_OUTPUT_PARM(port/reset/flush/smcfreq)` is key to decoding sysfs behavior.

## `sources/bpf-next/drivers/hwtracing/intel_th/intel_th.h`
- Shared Intel TH public/internal header describing device/driver model, controller capabilities, output descriptors, resource layout, scratchpad semantics, and exported APIs.
- Important symbols: `struct intel_th_output`, `struct intel_th_drvdata`, `struct intel_th_device`, `struct intel_th_driver`, `struct intel_th`; helpers like `intel_th_output_assigned()`, `to_intel_th()`, `to_intel_th_hub()`, `intel_th_device_get_resource()`.
- Dependencies/integration: central contract between `core.c`, PCI glue, and all subdrivers; includes device-type enums, MMIO window indices, output-type enums, and scratchpad bit meanings.
- Risks/study notes: several helpers assume topology invariants (`OUTPUT` child of `SWITCH`); capability bits alter runtime behavior materially (`multi_is_broken`, `host_mode_only`, `has_mintctl`, `tscu_enable`).

## `sources/bpf-next/drivers/hwtracing/intel_th/msu-sink.c`
- Example pluggable MSU buffer backend registering a software “sink” via `module_intel_th_msu_buffer`.
- Important symbols: `struct msu_sink_private`; callbacks `assign`, `unassign`, `alloc_window`, `free_window`, `ready`; fixed `MAX_SGTS`.
- Dependencies/integration: depends on the public Linux Intel TH MSU buffer interface (`linux/intel_th.h`) and on `intel_th_msc_window_unlock()` to re-arm processed windows.
- Risks/study notes: allocation error paths do not free already allocated DMA blocks within a partially built window here, so cleanup responsibility depends on surrounding caller patterns; useful as a reference implementation for custom sinks.

## `sources/bpf-next/drivers/hwtracing/intel_th/msu.c`
- Memory Storage Unit output driver. Manages trace buffers, single vs multiblock modes, optional external buffer backends, userspace read/mmap access, window lockout state machine, and IRQ-driven window rotation.
- Important symbols: `struct msc`, `struct msc_window`, `struct msc_iter`; buffer registry `intel_th_msu_buffer_register/unregister`; trace lifecycle `msc_configure()/msc_disable()`; exported `intel_th_msc_window_unlock()`.
- Dependencies/integration: binds to `msc` output subdevices from core/GTH; uses `msu.h` block-descriptor format, `intel_th_trace_*()` controller calls, and optional buffer plugins like `msu-sink.c`.
- Risks/study notes: concurrency is the hard part here: `user_count`, `mmap_count`, `buf_mutex`, per-window `lo_lock`, and IRQ/workqueue interactions jointly protect buffer ownership; multiblock mode depends on precise `WIN_READY/INUSE/LOCKED` transitions and can stop tracing if the next window is unavailable.

## `sources/bpf-next/drivers/hwtracing/intel_th/msu.h`
- MSU register definitions and on-buffer descriptor format for multiblock tracing.
- Important symbols: `struct msc_block_desc`, `MSC_BDESC`, `DATA_IN_PAGE`, `MSC_SW_TAG_*`, `MSC_HW_TAG_*`, helper predicates `msc_data_sz()`, `msc_block_wrapped()`, `msc_block_last_written()`.
- Study note: this header defines the hardware/software buffer ABI that `msu.c` parses and relinks.

## `sources/bpf-next/drivers/hwtracing/intel_th/pci.c`
- PCI transport driver that discovers Intel TH hardware, maps BARs, allocates IRQ vectors, applies per-device quirks/capabilities, and hands resources to `intel_th_alloc()`.
- Important symbols: BAR index enum, `intel_th_pci_probe/remove`, quirk tables `intel_th_1x_multi_is_broken` and `intel_th_2x`, large `intel_th_pci_id_table`.
- Dependencies/integration: depends on `pci_ids.h` ID constants and `intel_th_alloc()` from core; assigns controller-level `activate/deactivate` hooks that twiddle PCI config register `NPKDSC`.
- Risks/study notes: `intel_th_pci_deactivate()` writes the same `NPKDSC_TSACT` bit as activate, so semantics rely on hardware interpretation rather than toggling; resource array layout must stay aligned with `enum th_mmio_idx`.

## `sources/bpf-next/drivers/hwtracing/intel_th/pci_ids.h`
- Flat list of Intel PCI device IDs supported by the TH PCI driver.
- Important content: `PCI_DEVICE_ID_INTEL_NPK_*` constants spanning many Intel generations/platform roles.
- Study note: acts as generated/static identification data only; no behavior beyond enabling `pci.c` table readability.

## `sources/bpf-next/drivers/hwtracing/intel_th/pti.c`
- PTI/LPP output driver exposing sysfs controls for output width, freerunning clock, divider, and LPP destination selection, then programming `PTI_CTL` on activation.
- Important symbols: `struct pti_device`, `pti_mode[]`, `pti_width_mode()`, `intel_th_pti_activate()/deactivate()`, shared probe for both `"pti"` and `"lpp"` drivers.
- Dependencies/integration: binds to core-created `pti`/`lpp` outputs; uses `intel_th_trace_enable/disable()` for switch-side control and `pti.h` register/bit definitions.
- Risks/study notes: `clock_divider_store()` stores the raw divisor into `clkdiv` even though `clock_divider_show()` interprets it as a shift count, so behavior merits validation; LPP-specific destination handling is conditional on hardware-present bits latched at probe.

## `sources/bpf-next/drivers/hwtracing/intel_th/pti.h`
- PTI control-register offsets and bit masks, including LPP-specific capability/destination bits.
- Important symbols: `REG_PTI_CTL`, `PTI_EN`, `PTI_MODE`, `PTI_CLKDIV`, `PTI_PATGENMODE`, `LPP_DEST_*`.
- Study note: shared by both PTI and LPP personalities.

## `sources/bpf-next/drivers/hwtracing/intel_th/sth.c`
- Software Trace Hub driver that registers Intel TH STH as a generic STM device and implements packet emission/linking through STM callbacks.
- Important symbols: `struct sth_device`; packet writer `sth_stm_packet()`; physical MMIO exposure via `sth_stm_mmio_addr()`; `sth_stm_link()` calls `intel_th_set_output()` to route a source master.
- Dependencies/integration: consumes two MMIO resources from Intel TH core (`STH` regs and software-channel window); integrates tightly with the generic STM subsystem via `stm_register_device()`.
- Risks/study notes: packet path must preserve STP encoding details and width handling; on 32-bit builds payload writes are capped at 4 bytes.

## `sources/bpf-next/drivers/hwtracing/intel_th/sth.h`
- STH register offsets and in-memory layout of one software channel aperture.
- Important symbols: `REG_STH_*`, `struct intel_th_channel`.
- Study note: the channel struct layout is part of the MMIO contract used by both direct mmap and `sth_stm_packet()`.

## `sources/bpf-next/drivers/hwtracing/ptt/Kconfig`
- Kconfig entry for HiSilicon PCIe Tune and Trace support.
- Important configuration: `CONFIG_HISI_PTT` depends on `PCI`, DMA/IOMEM, `PERF_EVENTS`, and `ARM64` or 64-bit compile-test; builds module `hisi_ptt`.
- Integration role: enables the entire `drivers/hwtracing/ptt` subtree.

## `sources/bpf-next/drivers/hwtracing/ptt/Makefile`
- Build glue for the HiSilicon PTT driver.
- Important configuration: `obj-$(CONFIG_HISI_PTT) += hisi_ptt.o`.
- Study note: single-object module, so all behavior resides in `hisi_ptt.c`.

## `sources/bpf-next/drivers/hwtracing/ptt/hisi_ptt.c`
- Main HiSilicon PTT PCI PMU driver. Handles tuning sysfs, trace DMA buffers, perf AUX streaming, PCI filter discovery/update, interrupt handling, CPU hotplug migration, and PMU registration.
- Important symbols: tuning helpers `hisi_ptt_tune_attr_show/store`; trace control `hisi_ptt_trace_start/end`, `hisi_ptt_update_aux()`, ISR `hisi_ptt_isr`; dynamic filter machinery using notifier + delayed work; perf callbacks `event_init/setup_aux/start/stop/add/del`.
- Dependencies/integration: depends on `hisi_ptt.h` register/config definitions, PCI/MSI, perf PMU APIs, IOMMU checks, and sysfs attribute groups. The PMU exposes format fields for filter/direction/type/format and uses AUX buffers for trace data.
- Risks/study notes: driver assumes direct/identity DMA mappings; filter updates are eventually consistent through FIFO + delayed work; perf session is globally serialized per device (`PERF_PMU_CAP_EXCLUSIVE` plus `pmu_lock`), and interrupt affinity must track tracing CPU to avoid perf context warnings.

## `sources/bpf-next/drivers/hwtracing/ptt/hisi_ptt.h`
- Shared types/constants for the HiSilicon PTT driver.
- Important symbols: register map and field masks (`HISI_PTT_TRACE_CTRL_*`, `HISI_PTT_DEVICE_RANGE_*`), PMU config encoding (`HISI_PTT_PMU_*`), and core structs `hisi_ptt_trace_ctrl`, `hisi_ptt_filter_desc`, `hisi_ptt_pmu_buf`, `hisi_ptt`.
- Study note: this header is the behavioral map for both sysfs and perf config ABI.

## `sources/bpf-next/drivers/hwtracing/stm/Kconfig`
- Kconfig menu for generic STM infrastructure, framing protocols, dummy device, and source drivers.
- Important configuration: `CONFIG_STM` selects `CONFIGFS_FS`; optional modules include `STM_PROTO_BASIC`, `STM_PROTO_SYS_T`, `STM_DUMMY`, `STM_SOURCE_CONSOLE`, `STM_SOURCE_HEARTBEAT`, `STM_SOURCE_FTRACE`.
- Integration role: establishes the generic trace-source/device ecosystem used by Intel STH and standalone test sources.

## `sources/bpf-next/drivers/hwtracing/stm/Makefile`
- Build rules for STM core, protocol drivers, dummy device, and source modules.
- Important mapping: `stm_core.o` from `core.o policy.o`; separate objects for `p_basic`, `p_sys-t`, console/heartbeat/ftrace, and dummy device.
- Study note: clarifies module boundaries in the STM subsystem.

## `sources/bpf-next/drivers/hwtracing/stm/console.c`
- Simple STM source that mirrors kernel console output to an STM link.
- Important symbols: static `stm_console` source device; link/unlink handlers register/unregister a `struct console`; `stm_console_write()` forwards to `stm_source_write()`.
- Dependencies/integration: depends on generic STM source registration and requires userspace/admin to link the source to an STM device via sysfs.
- Risks/study notes: source has exactly one channel and writes raw console bytes without extra framing beyond whatever STM protocol is active downstream.

## `sources/bpf-next/drivers/hwtracing/stm/core.c`
- Core STM class implementation. Provides STM device/source classes, character device I/O, source-to-device linking, master/channel allocation, protocol registration, mmap/write/ioctl paths, runtime PM handling, and exported APIs.
- Important symbols: classes `stm_class` and `stm_source_class`; lookup/ref helpers `stm_find_device()/stm_put_device()`; allocation flow `stm_output_assign()`; exported `stm_register_device()`, `stm_source_register_device()`, `stm_source_write()`, `stm_register_protocol()`, `stm_data_write()`.
- Dependencies/integration: depends on `stm.h`, configfs policy helpers in `policy.c`, and protocol drivers implementing `struct stm_protocol_driver`; Intel STH registers as an STM device, while console/ftrace/heartbeat register as STM sources.
- Risks/study notes: synchronization is layered (`SRCU` for source->stm dereference, mutex/spinlock for link lists, policy mutex for protocol/policy binding); user-facing character device IOCTL/mmap semantics depend on a prior policy assignment and optional device MMIO exposure.

## `sources/bpf-next/drivers/hwtracing/stm/dummy_stm.c`
- Test/dummy STM device module that discards packets and optionally fails link requests based on channel bitmask.
- Important symbols/config: module params `nr_dummies`, `fail_mode`, `master_min`, `master_max`, `nr_channels`; `dummy_stm_packet()` and `dummy_stm_link()`.
- Integration role: exercises STM class behavior without real hardware.
- Risks/study notes: useful for policy/link testing; DEBUG path can trace emitted packets but is compiled out here.

## `sources/bpf-next/drivers/hwtracing/stm/ftrace.c`
- STM source driver exporting ftrace output through STM.
- Important symbols: static `stm_ftrace` source, `stm_ftrace_write()` as `trace_export.write`, dynamic channel count `roundup_pow_of_two(num_possible_cpus())`.
- Dependencies/integration: depends on trace export API and generic STM source registration; per-CPU channeling assumes downstream allocation can satisfy that width.
- Risks/study notes: writes happen with preemption disabled, so `stm_source_write()` must stay lightweight.

## `sources/bpf-next/drivers/hwtracing/stm/heartbeat.c`
- Periodic test/source driver that emits a fixed heartbeat string over STM using hrtimers.
- Important symbols/config: module params `nr_devs`, `interval_ms`; per-device `active` flag; link/unlink start and cancel timers.
- Integration role: simple traffic generator for STM transports and policies.
- Risks/study notes: one channel per source; timer restarts depend on `active`, so unlink is the stop control.

## `sources/bpf-next/drivers/hwtracing/stm/p_basic.c`
- Default/basic STM framing protocol driver.
- Important symbols: `basic_write()` uses `stm_data_write()` then terminates with `STP_PACKET_FLAG`; protocol name is `"p_basic"`.
- Integration role: fallback framing used when no protocol suffix is specified in policy names; auto-requested by `stm_core_init()` when enabled.
- Study note: minimal wrapper over raw data packets, useful baseline before studying SyS-T.

## `sources/bpf-next/drivers/hwtracing/stm/p_sys-t.c`
- MIPI SyS-T framing protocol driver with configurable per-policy metadata like GUID, length emission, timestamps, and clock-sync intervals.
- Important symbols: SyS-T enums/macros, `struct sys_t_policy_node`, `struct sys_t_output`, configfs attrs (`uuid`, `do_len`, `ts_interval`, `clocksync_interval`), and `sys_t_write()`/`sys_t_clock_sync()`.
- Dependencies/integration: plugs into STM protocol registry; allocates policy-private state and per-output private state; has special compatibility path for STM ftrace sources using SBD-like framing.
- Risks/study notes: timing-based metadata emission uses jiffies intervals, so output behavior depends on traffic cadence; policy attributes are serialized via configfs subsystem mutex and materially alter on-wire framing.

## `sources/bpf-next/drivers/hwtracing/stm/policy.c`
- Configfs-based policy manager mapping logical identifiers to master/channel allocation ranges and binding one policy tree plus one framing protocol to each STM device.
- Important symbols: `struct stp_policy`, `struct stp_policy_node`; root subsystem `stp_policy_subsys`; lookup/bind helpers `stp_policy_node_lookup()`, `stp_policy_unbind()`, `get_policy_node_type()`.
- Dependencies/integration: consumed by `stm/core.c` for policy resolution during source/character-device assignment; optionally merges protocol-specific configfs attributes into policy-node types.
- Risks/study notes: only one policy may be bound per STM device at a time; node names encode `<device>[:<protocol>].<policy>` and parsing/binding failures are easy places to trace when configfs setup misbehaves.

## `sources/bpf-next/drivers/hwtracing/stm/stm.h`
- Internal STM subsystem header defining runtime objects and private APIs shared by `core.c`, `policy.c`, and protocol drivers.
- Important symbols: `struct stm_device`, `struct stm_source_device`, `struct stm_output`, `struct stm_protocol_driver`, `struct stp_master`, plus internal helpers for policy lookup and protocol registration.
- Integration role: establishes locking domains and object relationships used across the STM subsystem.
- Study note: `stm_output.pdrv_private` is the extension hook protocol drivers use for per-link state such as SyS-T metadata.
