## `sources/bpf-next/drivers/gpu/drm/i915/gvt/handlers.c`
Purpose: central MMIO emulation/registration table for GVT-g. It maps tracked guest register offsets to per-register read/write handlers, initializes device-specific handler sets for BDW/SKL/BXT families, and provides generic tracked-MMIO read/write dispatch plus restore paths after resume.

Important symbols/configuration: `intel_gvt_get_device_type()`, `setup_mmio_info()`, `intel_vgpu_mmio_reg_rw()`, `intel_gvt_setup_mmio_info()`, `intel_gvt_restore_fence()`, `intel_gvt_restore_mmio()`. The `MMIO_*` macros build handler tables with flags like `F_RO`, `F_MODE_MASK`, `F_GMADR`, `F_PM_SAVE`, `F_CMD_ACCESS`. Device masks `D_BDW`, `D_SKL`, `D_BXT`, etc. drive per-platform registration. `find_mmio_block()`/PVINFO block handling splits large MMIO ranges from individually tracked registers.

Dependencies/integration: depends heavily on i915 register definitions, engine topology, display register macros, GVT IRQ helpers (`intel_vgpu_reg_*_handler`), scheduler submission state, fence writeback, virtual display/DP AUX/I2C helpers, and guest pvinfo/page-table notification flows. `kvmgt.c` initialization calls `intel_gvt_setup_mmio_info()`, while `mmio.c` uses `intel_vgpu_mmio_reg_rw()` for live emulation.

Risks: very stateful and hardware-generation-specific. Many handlers synthesize status bits rather than reflecting hardware; drift from real i915 register semantics is a compatibility risk. Failsafe mode is triggered by unsupported guest behavior, so incorrect detection could degrade the VM. The huge manually enumerated MMIO list is error-prone for omissions/duplicates; `handle_mmio()` explicitly fails on duplicate registration.

Study notes: key conceptual split is between tracked virtual registers (`vgpu_vreg`) and occasional real hardware reads/writes (`mmio_read_from_hw`, fence restore, PM restore). Most interesting special cases are DP AUX/DPCD emulation, display flip/vblank event generation, execlist enable detection, forcewake emulation, PVINFO guest-host notifications, and platform-specific PLL/powerwell state synthesis.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/interrupt.c`
Purpose: virtual interrupt model for GVT-g. It emulates guest-visible IMR/IER/IIR/master interrupt register behavior, maps virtual events to interrupt bits/groups, propagates child IRQ state into upstream groups, and injects MSI into the guest via eventfd.

Important symbols/configuration: `intel_gvt_irq_info`, `intel_gvt_irq_map`, `gen8_irq_map`, `intel_vgpu_reg_imr_handler()`, `intel_vgpu_reg_ier_handler()`, `intel_vgpu_reg_iir_handler()`, `intel_vgpu_reg_master_irq_handler()`, `intel_vgpu_trigger_virtual_event()`. `gen8_init_irq()` defines the event-to-bit mapping for GT/DE/PCH/PCU groups and changes behavior for BDW vs gen9+ display IRQ layout.

Dependencies/integration: tied to `interrupt.h` enums/structures, MMIO handler registration in `handlers.c`, MSI state stored in `kvmgt.c` (`vgpu->msi_trigger`), and tracing hooks. Event producers across GVT call `intel_vgpu_trigger_virtual_event()` to surface flips, AUX, vblank, etc.

Risks: model assumes gen8-style hierarchy even for later platforms through reused `gen8_irq_ops`; that works only insofar as register/group mapping stays compatible with the subset used here. INTx support is basically absent downstream, so MSI is the practical path. Bit propagation logic mixes `ISR` and `IIR` depending on upstream group type; mistakes here would silently lose interrupts.

Study notes: the core pattern is “event -> set IIR bit if unmasked -> recompute upstream summary bits -> inject MSI if master permits it.” `update_upstream_irq()` is the main hierarchy reducer. `irq_name[]` is also a quick index of what virtual events GVT chooses to model.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/interrupt.h`
Purpose: public IRQ emulation definitions for the GVT subsystem.

Important symbols/configuration: `enum intel_gvt_event_type` enumerates all modeled engine/display/PCH/PCU events; `struct intel_gvt_event_info` binds each event to a register bit/group/handler; `struct intel_gvt_irq` is the per-device interrupt emulation state; `struct intel_gvt_irq_ops` abstracts platform logic. `INTEL_GVT_IRQ_BITWIDTH` is fixed at 32.

Dependencies/integration: consumed by `interrupt.c` and referenced by MMIO handlers in `handlers.c` and other GVT code when generating virtual events.

Risks: event enum and mapping tables must stay aligned; unused enum values still shape ABI-like internal indexing. The prototypes `gvt_ring_id_to_*` are declared here but not implemented in the visible subset, so their consumers live elsewhere.

Study notes: this header is the minimal semantic map for understanding which guest-visible events exist and how GVT groups them.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/kvmgt.c`
Purpose: mediated-device/VFIO integration layer for Intel GVT with KVM. It creates and registers vGPU VFIO devices, handles VFIO region/ioctl/read/write/mmap/IRQ operations, manages guest DMA pinning/mapping caches, page tracking notifier hookup, and global GVT device initialization/teardown/service-thread lifecycle.

Important symbols/configuration: VFIO offset macros, `struct vfio_region`, `struct vfio_edid_region`, `struct gvt_dma`, `intel_vgpu_read()/write()/mmap()/ioctl()`, `intel_vgpu_open_device()/close_device()`, `intel_gvt_dma_map_guest_page()`, `intel_gvt_page_track_add/remove()`, `intel_gvt_init_device()/clean_device()`, `gvt_service_thread()`. Device info is initialized in `init_device_info()` with fixed sizes like `mmio_size = 2 MiB`, `gtt_start_offset = 8 MiB`, `gtt_entry_size = 8`.

Dependencies/integration: bridges VFIO/mdev/KVM APIs with core GVT modules: MMIO (`intel_vgpu_emulate_mmio_*`), config space, GGTT, opregion/EDID regions, IRQ injection, scheduler service requests, firmware/MMIO/GTT/command parser initialization, idle vGPU creation. It is the main entry point that wires the subsystem into the kernel via `module_init()` and `mdev_register_driver()`.

Risks: lots of user/kernel boundary handling. Region indexing and offset math must stay exact. DMA cache correctness depends on refcounting and matching unmap paths; bugs can leak pins or DMA mappings. `intel_vgpu_read()`/`write()` collapse all copy failures to `-EFAULT`, which can hide underlying emulation errors. INTx methods are stubs, so functionality depends on MSI/eventfd. Concurrency is nontrivial: `gvt->lock`, `sched_lock`, `cache_lock`, `vgpu_lock`, KVM track callbacks, and service thread interactions all coexist.

Study notes: read this in layers: VFIO region surface, DMA cache/page tracking, per-vGPU lifecycle, then global GVT device lifecycle. The service thread is the async control plane for scheduling and vblank emulation.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio.c`
Purpose: guest physical address to MMIO/GGTT emulation path plus virtual MMIO reset/init/cleanup.

Important symbols/configuration: `intel_vgpu_gpa_to_mmio_offset()`, `intel_vgpu_emulate_mmio_read()`, `intel_vgpu_emulate_mmio_write()`, `intel_vgpu_reset_mmio()`, `intel_vgpu_init_mmio()`. `reg_is_mmio` and `reg_is_gtt` derive dispatch from `device_info.mmio_size` and `gtt_start_offset`. Failsafe mode falls back to direct virtual register or GGTT shadow access via `failsafe_emulate_mmio_rw()`.

Dependencies/integration: dispatches MMIO accesses into `intel_vgpu_mmio_reg_rw()` from `handlers.c` and GGTT emulation helpers elsewhere. Reset loads a firmware MMIO snapshot from `gvt->firmware.mmio`, and applies extra reset fixups for GuC/BXT display PHY state.

Risks: address-space partitioning is hard-coded by device info; misconfiguration can redirect accesses to wrong paths. In non-failsafe mode, alignment/range checks are strict and errors only log generic failures. The “fallback to GPA read/write” path for non-MMIO/non-GTT accesses can blur layering and deserves attention when tracing unexpected accesses.

Study notes: this file is the runtime gatekeeper. The semantic behavior lives mostly in `handlers.c`; this file decides whether an access is MMIO, GGTT, foreign GPA, or failsafe shadow access.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio.h`
Purpose: MMIO emulation interface and device-family flag definitions.

Important symbols/configuration: device masks `D_BDW`, `D_SKL`, `D_KBL`, `D_BXT`, `D_CFL` and grouped aliases like `D_SKL_PLUS`, `D_BDW_PLUS`; `gvt_mmio_func`; `struct intel_gvt_mmio_info`; prototypes for MMIO setup, access, and restore.

Dependencies/integration: shared contract for `handlers.c`, `mmio.c`, and any caller that needs tracked MMIO metadata or dispatch.

Risks: device-family masks are central to handler registration; adding a new platform requires careful propagation through these bitmasks and the registration code. `struct intel_gvt_mmio_info` embeds `ro_mask` semantics that callers must honor consistently.

Study notes: treat this as the schema for the MMIO subsystem: tracked offset, read/write callbacks, and per-register flags live elsewhere but revolve around this struct and these masks.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio_context.c`
Purpose: save/restore/switch engine MMIO context when scheduling engines between host and vGPUs, including special handling for inhibit contexts, TLB invalidate MMIO, and gen9 MOCS/L3CC state.

Important symbols/configuration: `struct engine_mmio`, `gen8_engine_mmio_list`, `gen9_engine_mmio_list`, `intel_gvt_switch_mmio()`, `intel_gvt_init_engine_mmio_context()`, `intel_vgpu_restore_inhibit_context()`, `is_inhibit_context()`. Gen9-specific caches are in static `gen9_render_mocs`. `gen8_tlb_mmio_offset_list` defines per-engine invalidate registers.

Dependencies/integration: depends on i915 request/ring emission helpers (`MI_LOAD_REGISTER_IMM`, `intel_ring_begin`, `emit_flush`), scheduler ownership switching, uncore raw register access, and `vgpu_vreg` as the saved MMIO image. `sched_policy.c` calls `intel_gvt_switch_mmio()` when a vGPU stops owning an engine.

Risks: correctness is tightly coupled to engine register lists and context image semantics. The `in_context` distinction is critical on gen9; wrong classification causes double-restore or missed restore. Static `gen9_render_mocs` cache is global, so initialization assumptions matter. Forcewake coverage is manual.

Study notes: main mental model is “tracked engine registers are part of execution context switching, but some are restored by context images and some by explicit MMIO writes.” The inhibit-context path shows how GVT patches state by emitting LRI commands into the request stream.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/mmio_context.h`
Purpose: public interface for engine MMIO context switching/restoration.

Important symbols/configuration: prototypes for `intel_gvt_switch_mmio()`, `intel_gvt_init_engine_mmio_context()`, `is_inhibit_context()`, `intel_vgpu_restore_inhibit_context()`.

Dependencies/integration: used by scheduling/submission code that must transfer engine-specific MMIO state across vGPU/host ownership transitions.

Risks: header guard name `__GVT_RENDER_H__` is broader/misleading relative to file purpose, which may reflect historical evolution.

Study notes: this file is small but marks the seam between scheduler/submission and low-level MMIO state management.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/opregion.c`
Purpose: emulates Intel graphics OpRegion/VBT for guests and handles a limited subset of guest SWSCI OpRegion requests.

Important symbols/configuration: `virt_vbt_generation()` builds a synthetic VBT with four DP child devices; `intel_vgpu_init_opregion()`, `intel_vgpu_opregion_base_write_handler()`, `intel_vgpu_clean_opregion()`, `intel_vgpu_emulate_opregion_request()`. Constants come from `reg.h` (`INTEL_GVT_OPREGION_*`, SWSCI bits).

Dependencies/integration: depends on GVT guest GPA read/write helpers, PCI config SWSCI/opregion base handling elsewhere, and display VBT structures from `intel_vbt_defs.h`. `kvmgt.c` later exposes the prepared opregion via a VFIO vendor region.

Risks: intentionally narrow emulation. Runtime services beyond capability queries are logged as unsupported and return generic failure. VBT contents are hardcoded for DP-only virtual connectors and an old BDB version; guest assumptions outside that model may break. The comment about forcing CLID to “OPEN” indicates compatibility hacks.

Study notes: separate the two roles: static opregion/VBT memory image construction and dynamic SWSCI request emulation. Only the former is rich; the latter mostly accepts capability queries and rejects runtime behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/page_track.c`
Purpose: per-vGPU guest page write-tracking registry layered over KVM write-protection support.

Important symbols/configuration: `intel_vgpu_find_page_track()`, `intel_vgpu_register_page_track()`, `intel_vgpu_unregister_page_track()`, `intel_vgpu_enable_page_track()`, `intel_vgpu_disable_page_track()`, `intel_vgpu_page_track_handler()`. Uses a radix tree keyed by guest frame number.

Dependencies/integration: calls `intel_gvt_page_track_add/remove()` from `kvmgt.c` to actually enable KVM write tracking, then dispatches write callbacks to GVT subsystems that registered handlers.

Risks: single handler per GFN; duplicate registration returns `-EEXIST`. On failsafe, it removes KVM write protection instead of invoking the handler, which prevents future exits but may let state drift silently. The comment typo (“tacked”, “writed”) is harmless but reflects aging code.

Study notes: this is a thin registry, not the trapping mechanism itself. Real tracking activation lives in the KVM/VFIO side; this layer just stores handlers and bookkeeping.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/page_track.h`
Purpose: page-tracking API and per-page tracking record type.

Important symbols/configuration: `gvt_page_track_handler_t`, `struct intel_vgpu_page_track`, and register/enable/disable/handler prototypes.

Dependencies/integration: used by GVT memory-management code that wants to observe guest writes to specific GFNs.

Risks: handler signature uses `int bytes` in the typedef while the public dispatcher uses `unsigned int bytes`; callers need to stay sane on size values.

Study notes: concise header; the key idea is that “tracked” means KVM write-protected plus a registered callback.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/reg.h`
Purpose: GVT-local register/macro definitions that supplement upstream i915 register headers.

Important symbols/configuration: PCI config offsets (`INTEL_GVT_PCI_SWSCI`, `INTEL_GVT_PCI_OPREGION`), OpRegion offsets/bitfields, flip-event helpers (`SKL_FLIP_EVENT`, `REG_50080*`), masked-bit helpers (`IS_MASKED_BITS_ENABLED`, `GFX_MODE_BIT_SET_IN_MASK`), forcewake register offsets, GMBUS/PCH panel power offsets, TRTT/TRVA helpers, and ring buffer masks.

Dependencies/integration: heavily consumed by `handlers.c`, `opregion.c`, `mmio_context.c`, and config/MMIO emulation code.

Risks: some definitions duplicate or work around upstream i915 changes (`/* XXX FIXME i915 has changed PP_XXX definition */`). If upstream register layouts evolve, this private header can drift.

Study notes: this file is best read as the local semantic glue for registers that GVT needs but cannot rely on from shared headers in stable form.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/sched_policy.c`
Purpose: implements the GVT vGPU scheduling policy, a timer-driven fair-ish time-slice scheduler with temporary startup priority and per-vGPU weighted shares.

Important symbols/configuration: `struct vgpu_sched_data`, `struct gvt_sched_data`, `intel_gvt_schedule()`, `intel_vgpu_start_schedule()`, `intel_vgpu_stop_schedule()`, `intel_gvt_kick_schedule()`. Policy constants: `GVT_DEFAULT_TIME_SLICE` = 1 ms, `GVT_SCHED_VGPU_PRI_TIME` = 2 s, time-slice rebalance every `GVT_TS_BALANCE_PERIOD_MS` = 100 ms over `GVT_TS_BALANCE_STAGE_NUM` stages.

Dependencies/integration: consumes workload queues, scheduler state (`current_vgpu`, `next_vgpu`, `current_workload`, `engine_owner`), service requests from the thread in `kvmgt.c`, and MMIO context switching via `intel_gvt_switch_mmio()` when stopping a vGPU. Uses `sched_lock` for global policy state.

Risks: fairness is approximate and depends on periodic debt carry-over in `left_ts`; starvation/latency behavior under skewed workloads deserves scrutiny. `find_busy_vgpu()` uses LRU plus temporary priority, not deep workload metrics. Stopping a scheduled vGPU mutates both scheduler pointers and engine ownership under mixed mutex/spinlock/runtime-PM contexts.

Study notes: the scheduler chooses a vGPU only when there is pending workload; otherwise it can schedule the idle vGPU. The key separation is policy decision here vs actual workload dispatch elsewhere.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/sched_policy.h`
Purpose: public scheduler-policy interface for global GVT and per-vGPU lifecycle hooks.

Important symbols/configuration: `struct intel_gvt_sched_policy_ops` plus init/clean/start/stop/kick function prototypes.

Dependencies/integration: used by `sched_policy.c` and by core GVT lifecycle code in `kvmgt.c` and vGPU setup/teardown paths.

Risks: only one concrete policy is visible here, but the ops table suggests pluggability; consumers must assume callbacks may sleep because implementation uses mutexes and timers.

Study notes: this header defines the policy seam; the rest of the scheduler framework hangs off these ops.
