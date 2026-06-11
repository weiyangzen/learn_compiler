## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_vop2_reg.c`
Purpose: SoC description and control logic for Rockchip VOP2 display engines. The file mixes static hardware capability tables with the runtime helpers that program interface muxing, layer mixing, alpha blending, delays, and platform-driver registration.

Important symbols/configuration: `formats_*` and `format_modifiers*` define per-window pixel-format and AFBC support; `rk3568_vop_*_regs` / `rk3576_vop_*_regs` map logical `VOP2_WIN_*` fields to hardware `reg_field`s, with `.reg = 0xffffffff` marking unsupported features; `rk3568_vop_video_ports`, `rk3576_vop_video_ports`, `rk3588_vop_video_ports` describe VP limits/LUT sizes/delay budgets; `rk*_vop_win_data` encodes plane topology, VP routing masks, AXI IDs, scaling limits, rotations, and plane type; `rk*_regs_dump` gives debug dump regions; `rk*_vop_ops` plugs SoC-specific `setup_intf_mux`, background-delay, and overlay programming into `vop2_data`; `vop2_dt_match` binds DT compatibles to those descriptors.

Dependencies/integration: depends heavily on `rockchip_drm_vop2.h` for register macros, enums, structure layouts, and helpers like `vop2_readl`, `vop2_writel`, `vop2_vp_write`, `vop2_cfg_done`, `vop2_cluster_window`; integrates with DRM atomic plane/CRTC state, `regmap` GRF writes, and Linux component framework.

Runtime logic: `rk3568_set_intf_mux`, `rk3576_set_intf_mux`, and `rk3588_set_intf_mux` compute interface clocking/mux/polarity differently per generation; `vop2_parse_alpha`, `vop2_setup_cluster_alpha`, and `vop2_setup_alpha` convert DRM blend state into hardware alpha-control words; `rk3568_vop2_setup_layer_mixer` handles shared layer/port mux registers with polling and locking because multiple VPs share the same overlay state; rk3576 simplifies this with per-VP overlay registers.

Risks: this is hardware-table-heavy code with many magic offsets/bitfields, so copy/paste mistakes are easy and failures are device-specific; the alpha control union relies on compiler bitfield layout matching the hardware contract; overlay migration on rk3568/rk3588 is concurrency-sensitive and guarded with explicit polling of old config state; AXI ID comments for rk3576 describe hard failure modes if invalid IDs are used.

Study notes: read this as two layers: first the static capability database (`vop2_data` trees), then the small set of runtime state-programming helpers. The `.ops` and `vop2_dt_match` tables are the entry points tying both together.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_vop_reg.c`
Purpose: register/capability database for pre-VOP2 Rockchip display controllers plus minimal platform-driver glue. Unlike the VOP2 file, this one is almost entirely declarative.

Important symbols/configuration: `VOP_REG`, `VOP_REG_SYNC`, and `VOP_REG_MASK_SYNC` build `struct vop_reg` descriptors that encode offset/mask/shift plus write semantics; format arrays (`formats_win_full`, `_10`, `formats_win_lite`) and modifier arrays define plane capabilities; SoC-specific `struct vop_win_phy`, `vop_scl_regs`, `vop_intr`, `vop_modeset`, `vop_output`, `vop_common`, `vop_misc`, `vop_afbc`, and `vop_yuv2yuv_phy` instances describe each block; `rk3036_vop`, `px30_vop_big`, `rk3399_vop_big`, etc. aggregate those into per-compatible `struct vop_data`.

Dependencies/integration: depends on `rockchip_drm_vop.h`, `rockchip_vop_reg.h`, and `rockchip_drm_drv.h` for structure definitions, register constants, and component callbacks. It integrates with the Linux component framework through `vop_probe`/`vop_remove` and with OF matching via `vop_driver_dt_match`.

Integration role: this file is the hardware description source that the generic Rockchip VOP driver logic consumes. The driver can stay mostly generic because these tables say which registers implement enable, format, alpha, scaling, interrupts, outputs, LUT size, AFBC, and YUV conversion on each SoC variant.

Risks: data duplication is high, especially where later SoCs reuse earlier register layouts with small differences; wrong `base` offsets or reused `phy` tables can silently misprogram hardware; comments show intentional compromises, such as rk3288 using an overlay plane as cursor because the dedicated cursor path needs special alpha handling.

Study notes: track one SoC end-to-end by following its `vop_data` aggregate back into its `common`, `output`, `intr`, and `win` tables. The register macros carry synchronization semantics, so they are more than plain offsets.

## `sources/bpf-next/drivers/gpu/drm/rockchip/rockchip_vop_reg.h`
Purpose: central register-offset header for legacy Rockchip VOP generations. It is effectively the low-level ABI between the declarative tables in `rockchip_vop_reg.c` and the actual MMIO blocks.

Important symbols/configuration: large groups of `#define` offsets for rk3288, rk3368, rk3366, rk3399, rk3328, rk3036, rk3126, px30, rk3188, rk3066, and rk3506; names cover global control, window control, scaling, blending, interrupts, AFBC, color processing, LUTs, MMU, and timing registers.

Dependencies/integration: consumed directly by `rockchip_vop_reg.c` macros like `VOP_REG(...)`; the naming convention lets higher-level tables remain readable without embedding raw offsets.

Risks: this header is correctness-critical and difficult to review because it is a dense list of constants. Any wrong offset misroutes register programming with no type safety. The repeated cross-SoC naming also invites accidental reuse of the wrong generation’s constant.

Study notes: use it as a lookup table, not a narrative source. The register blocks are grouped by SoC, so keeping the corresponding `vop_data` open beside it is the fastest way to understand which constants matter for a given variant.

## `sources/bpf-next/drivers/gpu/drm/scheduler/Makefile`
Purpose: Kbuild file for the DRM GPU scheduler core.

Important symbols/configuration: `gpu-sched-y := sched_main.o sched_fence.o sched_entity.o` builds the composite `gpu-sched.o`; `obj-$(CONFIG_DRM_SCHED) += gpu-sched.o` gates the subsystem on `CONFIG_DRM_SCHED`; `obj-$(CONFIG_DRM_SCHED_KUNIT_TEST) += tests/` includes KUnit tests conditionally.

Dependencies/integration: hooks the scheduler core and its test subdirectory into the DRM build.

Risks: minimal; build composition is simple. The main study value is knowing that trace/entity/fence/main are the core compilation units and tests are optional.

Study notes: this is the module boundary for the scheduler subset.

## `sources/bpf-next/drivers/gpu/drm/scheduler/gpu_scheduler_trace.h`
Purpose: tracepoint definitions for the DRM GPU scheduler, with several events treated as stable userspace trace uAPI.

Important symbols/configuration: `TRACE_SYSTEM gpu_scheduler`; `DECLARE_EVENT_CLASS(drm_sched_job)` captures shared fields for queue/run events; `DEFINE_EVENT` instantiates `drm_sched_job_queue` and `drm_sched_job_run`; separate `TRACE_EVENT`s define `drm_sched_job_done`, `drm_sched_job_add_dep`, and `drm_sched_job_unschedulable`. Recorded fields include scheduler/ring name, device name, queue depth, in-flight credit count, fence context/seqno, and `drm_client_id`.

Dependencies/integration: used by `sched_entity.c` and `sched_main.c`; relies on `drm_sched_job_arm()` having run so `sched_job->sched` and `sched_job->s_fence` are valid, which the file documents explicitly. `TRACE_INCLUDE_PATH` is set to the scheduler directory for `define_trace.h`.

Risks: the trace ABI is documented as stable for several events, so field/layout changes are compatibility-sensitive. The tracepoints also assume scheduler/fence members are initialized correctly.

Study notes: this file documents the scheduler lifecycle well. The comments around stable trace events are effectively part of the subsystem contract.

## `sources/bpf-next/drivers/gpu/drm/scheduler/sched_entity.c`
Purpose: implementation of scheduler entities, which are per-context software queues feeding jobs into GPU schedulers.

Important symbols/configuration: `drm_sched_entity_init` sets queue state, scheduler selection metadata, fence context pair, and idle completion; `drm_sched_entity_modify_sched`, `drm_sched_entity_set_priority`, and `drm_sched_entity_select_rq` manage runtime scheduler selection; `drm_sched_entity_flush`, `fini`, and `destroy` handle teardown; `drm_sched_entity_pop_job` resolves dependencies, updates `last_scheduled`, pops the queue, and maintains FIFO heap ordering; `drm_sched_entity_push_job` queues work and activates the runqueue; internal kill paths (`drm_sched_entity_kill*`) drain pending jobs on fatal teardown.

Dependencies/integration: depends on `sched_internal.h`, `gpu_scheduler_trace.h`, `drm/gpu_scheduler.h`, `dma_fence`, xarray dependency storage, `spsc_queue`, RCU, and wait/completion primitives. It interacts closely with scheduler runqueues implemented in `sched_main.c`.

Integration role: this is the bridge between client job submission and scheduler execution. It owns dependency wait state, entity-to-runqueue membership, fairness metadata, and job ordering guarantees.

Risks: concurrency is the dominant concern. The file mixes spinlocks, completions, waitqueues, RCU, barriers (`rmb`, `smp_wmb`, `smp_rmb`), and asynchronous fence callbacks. Lifetime handling is subtle in kill/flush paths, especially when converting scheduled fences to finished fences and when setting `sched_job->entity = NULL` after dequeue. `drm_sched_entity_init` also allows initialization before schedulers are fully ready, which is convenient but easy for drivers to misuse.

Study notes: the critical execution path is `drm_sched_entity_push_job` -> scheduler wakeup -> `drm_sched_entity_pop_job`. The kill path is worth separate study because it explains how the subsystem handles process death and dependency cleanup without corrupting fence ordering.

## `sources/bpf-next/drivers/gpu/drm/scheduler/sched_fence.c`
Purpose: implementation of `drm_sched_fence`, the two-stage fence object used by the scheduler (`scheduled` and `finished`).

Important symbols/configuration: slab cache lifecycle via `drm_sched_fence_slab_init`/`_fini`; `drm_sched_fence_alloc`, `drm_sched_fence_init`, and `drm_sched_fence_free`; `drm_sched_fence_scheduled` and `drm_sched_fence_finished` signal the two fence stages; `drm_sched_fence_set_parent` and `drm_sched_fence_set_deadline_finished` propagate parent-fence linkage and deadlines; `to_drm_sched_fence` identifies whether a `dma_fence *` points at the `scheduled` or `finished` subobject.

Dependencies/integration: depends on `dma_fence` ops, RCU freeing, slab allocation, and `sched_internal.h`. Called from the scheduler main path when jobs are armed, scheduled, completed, or cleaned up.

Integration role: the fence pair gives the scheduler an internal execution milestone (`scheduled`) and an externally meaningful completion milestone (`finished`). Parent hardware fences are attached after submission so drivers can delegate to firmware or hardware completion signals.

Risks: lifetime/order rules are subtle. The code uses release/acquire ordering around `parent` to synchronize deadline propagation with parent installation. Cleanup differs depending on whether `drm_sched_job_arm()` has run, so callers must respect the documented “point of no return.” Misusing `drm_sched_fence_free` after initialization would violate the intended lifecycle.

Study notes: the paired-fence design is central to understanding later code in `sched_main.c`. Pay attention to why `scheduled` owns an extra reference to `finished` and why `finished.release` drops it.

## `sources/bpf-next/drivers/gpu/drm/scheduler/sched_internal.h`
Purpose: private scheduler header for cross-file internals shared by `sched_main.c`, `sched_entity.c`, and `sched_fence.c`.

Important symbols/configuration: global policy declarations `drm_sched_policy`, `DRM_SCHED_POLICY_RR`, `DRM_SCHED_POLICY_FIFO`; internal function prototypes for wakeup, runqueue management, entity selection/pop, and fence helpers; inline queue helpers `drm_sched_entity_queue_pop`, `drm_sched_entity_queue_peek`, and readiness predicate `drm_sched_entity_is_ready`.

Dependencies/integration: wraps public DRM scheduler types with private helpers and exposes the shared SPSC-queue manipulation API inside the subsystem.

Risks: small file, but the inline helpers encode assumptions used throughout the scheduler. `drm_sched_entity_is_ready` deliberately treats a non-NULL `dependency` as blocking, so callers must maintain that field carefully.

Study notes: this is the best compact map of subsystem boundaries: if a symbol is here, it is part of the scheduler’s internal contract across compilation units.

## `sources/bpf-next/drivers/gpu/drm/scheduler/sched_main.c`
Purpose: core DRM GPU scheduler implementation: runqueue selection, flow control, worker-thread orchestration, timeout handling, job lifecycle, and scheduler init/fini.

Important symbols/configuration: module parameter `drm_sched_policy`; credit accounting via `drm_sched_available_credits` and `drm_sched_can_queue`; runqueue helpers `drm_sched_rq_*`; entity selection paths `drm_sched_rq_select_entity_rr` and `_fifo`; worker entry points `drm_sched_run_job_work` and `drm_sched_free_job_work`; timeout/recovery functions `drm_sched_tdr_queue_imm`, `drm_sched_fault`, `drm_sched_suspend_timeout`, `drm_sched_resume_timeout`, `drm_sched_stop`, `drm_sched_start`, and deprecated `drm_sched_resubmit_jobs`; job APIs `drm_sched_job_init`, `arm`, dependency adders, and `cleanup`; lifecycle APIs `drm_sched_init`, `drm_sched_fini`, `drm_sched_wqueue_stop/start`, and `drm_sched_job_is_signaled`.

Dependencies/integration: depends on public DRM scheduler types, GEM reservation/syncobj APIs, `dma_fence`, workqueues, waitqueues, tracepoints, and the entity/fence internals. Drivers plug in behavior through `drm_sched_backend_ops` callbacks such as `run_job`, `free_job`, `timedout_job`, and `cancel_job`.

Integration role: this is the scheduling engine. It picks ready entities from priority runqueues, enforces credit limits, moves jobs to the pending list, arms timeout detection, tracks completion via hardware/software fences, and provides reset-recovery control flow.

Risks: this is highly concurrent state-machine code. Credit accounting must stay balanced across normal completion, timeout stop/start, and cancellation paths; the runqueue policy split means FIFO mode also depends on rb-tree ordering maintained by entity code; `drm_sched_job_init` contains an error path that logs through `job->sched->dev` before `job->sched` is initialized, which looks fragile in isolation; `drm_sched_resubmit_jobs` is explicitly deprecated and documented as architecturally problematic. Timeout recovery also relies on drivers following the documented `timedout_job` contract correctly.

Study notes: read the file in three passes: submission path (`job_init/arm/push` to `run_job_work`), completion path (`job_done` and free worker), then recovery path (`timedout`, `stop`, `start`). The top-of-file docs are unusually useful and match the implementation closely.

## `sources/bpf-next/drivers/gpu/drm/scheduler/tests/Makefile`
Purpose: Kbuild file for DRM scheduler KUnit tests.

Important symbols/configuration: `drm-sched-tests-y := mock_scheduler.o tests_basic.o` defines the test objects; `obj-$(CONFIG_DRM_SCHED_KUNIT_TEST) += drm-sched-tests.o` binds them to the KUnit config option.

Dependencies/integration: compiled only when scheduler KUnit testing is enabled; complements the parent scheduler `Makefile`.

Risks: none in logic terms. The file tells you tests are split into mock infrastructure plus basic cases.

Study notes: this is the visible test entry point for the scheduler subset, even though the actual test sources are not included here.
