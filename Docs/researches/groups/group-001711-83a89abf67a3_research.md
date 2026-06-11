## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_hfi.c`
- Purpose: host-side HFI transport and boot/runtime message orchestration between the kernel driver and GMU firmware.
- Important symbols:
  - `a6xx_hfi_queue_read` / `a6xx_hfi_queue_write`: shared-memory ring I/O with `dma_mb()`, `READ_ONCE`/`WRITE_ONCE`, history tracking, and non-legacy 4-dword alignment.
  - `a6xx_hfi_wait_for_msg_interrupt`, `a6xx_hfi_wait_for_ack`, `a6xx_hfi_send_msg`: synchronous request/ack path, including sequence numbering packed into the first dword.
  - `a6xx_hfi_send_perf_table*`, `a8xx_hfi_send_perf_table`: performance-vote table builders for legacy A6xx, newer A6xx, and A8xx table ABI.
  - `a6xx_hfi_send_bw_table` plus many `*_build_bw_table` helpers: bandwidth/CNOC vote tables, mostly hardcoded per GPU family, with `a6xx_generate_bw_table` as the data-driven path using BCM names and `cmd_db_read_addr()`.
  - `a6xx_hfi_start`, `a6xx_hfi_start_v1`, `a6xx_hfi_stop`, `a6xx_hfi_init`: boot sequencing and queue-table initialization.
- Dependencies: `a6xx_hfi.h` ABI structs/macros, GMU register helpers (`gmu_write`, `gmu_poll_timeout`), GPU-family predicates (`adreno_is_*`), Qualcomm command DB / TCS macros, completion handling during fault coredump.
- Integration role: this is the control-plane glue for GMU bringup and runtime policy changes such as perf/bw votes, IFPC enablement, ACD enablement, and slumber preparation.
- Risks:
  - `a8xx_hfi_send_perf_table()` allocates with `kzalloc()` and dereferences `tbl` without a null check.
  - `BUG_ON(HFI_HEADER_SIZE(hdr) > dwords)` turns malformed/corrupt firmware traffic into a hard kernel crash by design.
  - Many BW tables are hardcoded magic values with `TODO: bus scaling`; correctness depends on matching silicon.
  - Legacy/non-legacy queue semantics differ in queue IDs and padding rules; easy place for firmware ABI drift.
- Study notes: follow `a6xx_hfi_send_msg()` first, then the two startup paths (`legacy` vs non-legacy). The header layout is `seqnum | type | size | id`, and most higher-level behavior reduces to populating ABI structs and sending them through that path.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_hfi.h`
- Purpose: packed HFI ABI definitions shared with GMU firmware.
- Important symbols:
  - Queue ABI: `a6xx_hfi_queue_table_header`, `a6xx_hfi_queue_header`, `a6xx_hfi_queue`.
  - Header parsing macros: `HFI_HEADER_ID`, `HFI_HEADER_SIZE`, `HFI_HEADER_SEQNUM`.
  - Message IDs and payload structs for init, FW version, perf tables, BW table, ACD, feature control, generic table messages, GX/BW vote, and slumber prep.
  - Table ABI: `a6xx_hfi_table_entry`, `a6xx_hfi_table`, `HFI_TABLE_*`.
  - Feature IDs under `HFI_H2F_FEATURE_CTRL`, which define the firmware-visible feature namespace.
- Dependencies: Linux integer/bitfield helpers via included driver headers; consumed directly by `a6xx_hfi.c` and any code that fills HFI payloads.
- Integration role: this header is the contract layer; field order, packing, and array sizes define what the GMU firmware expects on the wire.
- Risks:
  - All structs are `__packed`; even small field changes are ABI-breaking.
  - Fixed-size arrays (`gx_votes[16]`, `cx_votes[4]`, BW matrix sizes, payload size 16) constrain what the C code can safely send/receive.
  - Comments like `FIXME: Do we need this` show some constants are historical rather than obviously validated.
- Study notes: treat this as the HFI schema. When reading `a6xx_hfi.c`, every message helper is just constructing one of these layouts and relying on the header macros here.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_preempt.c`
- Purpose: generic A6xx/A7xx-style ring preemption implementation, including watchdog, state transitions, per-ring save/restore records, and trigger/IRQ handling.
- Important symbols:
  - `a6xx_preempt_timer`: 10-second watchdog that marks preemption faulted and queues recovery.
  - `preempt_prepare_postamble` / `preempt_disable_postamble`: modifies a GPU-side command buffer used after context switch, tied to perf counter SRAM init.
  - `a6xx_preempt_irq`, `a6xx_preempt_trigger`, `a6xx_preempt_hw_init`: core preemption state machine.
  - `preempt_init_ring`, `a6xx_preempt_init`, `a6xx_preempt_fini`: BO allocation and lifecycle for preemption records and SMMU info.
- Dependencies: helpers from `a6xx_preempt.h`, GEM kernel BO allocation, MMU pagetable parameter query, tracepoints, GMU keepalive register access, recovery worker.
- Integration role: this is the scheduler-facing mechanism that lets multiple ringbuffers time-slice safely, update WPTR at the right time, and recover when CP context switching stalls.
- Risks:
  - `a6xx_preempt_fini()` only frees `preempt_bo[]` in this excerpt; the separately allocated `preempt_smmu_bo[]` and postamble BO are not released here.
  - `preempt_init_ring()` can return after the second BO allocation fails without cleaning up the first BO for that ring.
  - The logic is concurrency-heavy: state atomics, `eval_lock`, per-ring `preempt_lock`, and `restore_wptr` must remain consistent.
- Study notes: read this together with `a6xx_preempt.h`. The key design is “pick next ring, snapshot its SMMU/wptr state, arm watchdog, flip CP context-switch control, finish in IRQ, then retrigger if more work exists.”

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a6xx_preempt.h`
- Purpose: small inline helpers that define the preemption concurrency model.
- Important symbols:
  - `try_preempt_state()`: CAS-based state transition helper.
  - `set_preempt_state()`: forced state store with explicit memory barriers.
  - `update_wptr()`: writes ring WPTR back to hardware if `restore_wptr` was deferred.
  - `get_next_ring()`: selects the highest-priority non-empty ring, with special handling for the current ring’s fence progress.
- Dependencies: `struct a6xx_gpu`, `struct msm_ringbuffer`, register helpers like `a6xx_fenced_write()`, ringbuffer accessors such as `get_wptr()`.
- Integration role: all higher-level preemption code relies on these helpers for correctness; they centralize state transitions and ring selection policy.
- Risks:
  - `get_next_ring()` uses ring emptiness plus a current-ring fence heuristic; subtle scheduler bugs can hide here.
  - Barrier usage is intentional and easy to break if these helpers are “simplified.”
- Study notes: this header is the shortest path to understanding how preemption serializes work and why IRQ/submit paths can race safely.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a8xx_gpu.c`
- Purpose: A8xx-specific GPU bringup, register programming, preemption integration, fault handling, recovery, LLC setup, and runtime metrics.
- Important symbols:
  - Aperture helpers (`a8xx_aperture_*`, `a8xx_write_pipe`, `a8xx_read_pipe_slice`): serialize access to pipe/slice-scoped registers.
  - `a8xx_gpu_get_slice_info`: derives active slice mask, updates chip ID/name for post-fuse slice configurations.
  - `a8xx_idle`, `a8xx_flush`: ring drain and WPTR update logic integrated with preemption.
  - Init/config blocks: `a8xx_set_hwcg`, `a8xx_set_cp_protect`, `a8xx_set_ubwc_config`, `a8xx_nonctxt_config`, `a8xx_patch_pwrup_reglist`, `a8xx_cp_init`, `hw_init`.
  - Fault/recovery path: `a8xx_fault_handler`, `a8xx_cp_hw_err_irq`, `a8xx_fault_detect_irq`, `a8xx_irq`, `a8xx_recover`.
  - Misc ops: `a8xx_llc_activate`, `a8xx_bus_clear_pending_transactions`, `a8xx_gmu_get_timestamp`, `a8xx_gpu_busy`.
- Dependencies: A6xx core/GMU helpers, MMU and GEM support, LLCC APIs, PM domains/runtime PM, device-frequency data, tracepoints, many `REG_A8XX_*` XML-generated register macros.
- Integration role: this is the per-generation `funcs` backend for A8xx hardware. It owns hardware init order, CP/SQE setup, secure-mode exit, noncontext programming, and interrupt-driven fault handling.
- Risks:
  - Heavy use of hardcoded magic register values and tables (bicubic weights, UBWC modes, protection spans).
  - `a8xx_patch_pwrup_reglist()` snapshots live register state into a GPU buffer; stale assumptions there can break IFPC/preemption restore.
  - Secure-mode fallback behavior depends on zap-shader availability and correct DT/firmware setup.
  - Runtime mutation of `chip_id`/GPU name based on slice mask is correct but non-obvious for downstream consumers.
- Study notes: the file is easiest to read in phases: aperture model, config helpers, `hw_init()`, then IRQ/recovery. The aperture lock is the central A8xx-specific concept because BR/BV/LPAC register views are multiplexed.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a8xx_preempt.c`
- Purpose: A8xx-specific preemption trigger/IRQ path using A8xx register definitions while reusing the generic preemption model.
- Important symbols:
  - `preempt_prepare_postamble` / `preempt_disable_postamble`: same idea as A6xx, but targeting `REG_A8XX_RBBM_PERFCTR_*`.
  - `a8xx_preempt_keepalive_vote`, `a8xx_preempt_irq`, `a8xx_preempt_hw_init`, `a8xx_preempt_trigger`.
- Dependencies: `a6xx_preempt.h` helpers, GMU register writes, tracepoints, A8xx context-switch register macros, `struct a7xx_cp_smmu_info`.
- Integration role: paired with `a8xx_gpu.c`; it is the generation-specific IRQ/trigger half, while allocation/lifecycle still comes from the generic preemption code path elsewhere.
- Risks:
  - This is near-duplicate logic of `a6xx_preempt.c`; divergence between the two copies is a maintenance hazard.
  - It assumes the generic BO/init helpers remain layout-compatible with A8xx register expectations.
- Study notes: diff this file against `a6xx_preempt.c` to isolate exactly what changed for A8xx: mostly register addresses and keepalive register names, not the state machine itself.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_device.c`
- Purpose: common Adreno platform-driver entrypoint, chip identification, module parameters, firmware/load sequencing, and PM/component glue.
- Important symbols:
  - Module params: `hang_debug`, `snapshot_debugbus`, `enable_preemption`, `disable_acd`, `skip_gpu`.
  - `adreno_info()`: chip ID lookup across generation gpulists.
  - `adreno_load_gpu()`: firmware load, optional ucode load, runtime PM enable, first HW init, debugfs hookup.
  - `find_chipid()`: DT parsing from `compatible` or legacy `qcom,chipid`.
  - `adreno_has_gpu`, `adreno_bind`, `adreno_unbind`, `adreno_probe`, `adreno_remove`, `adreno_shutdown`.
  - `adreno_runtime_suspend` / `resume`, `adreno_system_suspend` / `resume`, scheduler parking helpers.
- Dependencies: component framework, runtime/system PM, DT helpers, generation-specific gpulists and init callbacks.
- Integration role: this is the top-level bridge from platform device discovery to a concrete `msm_gpu` instance and its lifecycle.
- Risks:
  - `config` in `adreno_bind()` is a `static struct adreno_platform_config`; that is shared mutable state across binds.
  - `find_chipid()` reads only the first `compatible` string for the modern path.
  - `skip_gpu` suppresses registration entirely and can make the driver appear absent by configuration alone.
- Study notes: this file explains control flow better than hardware details. Read it to understand when generation-specific code runs and how suspend avoids racing the DRM scheduler.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gen7_0_0_snapshot.h`
- Purpose: declarative crashdump/snapshot register manifest for Gen7.0.0 GPUs and GMU.
- Important symbols:
  - `gen7_0_0_debugbus_blocks`, `gen7_0_0_shader_blocks`.
  - Large register-range arrays for GPU, GMU, GMUGX, RSCC, CPR, GPUCC, CX misc, DPM, plus pipe/cluster-specific ranges.
  - `gen7_0_0_clusters` and `gen7_0_0_sptp_clusters`: map cluster + pipe + forced-context state to register lists, with optional selector registers like `gen7_0_0_rb_rac_sel`.
  - `gen7_0_0_reg_list` and `gen7_0_0_external_core_regs`: top-level collections used by snapshot code.
- Dependencies: `a6xx_gpu_state.h` types/macros and register constants.
- Integration role: snapshot code consumes these static tables instead of hardcoding generation logic in C; this header is effectively data-driven debug tooling.
- Risks:
  - Large hardcoded ranges are easy to get subtly wrong and hard to review.
  - The dump format relies on `UINT_MAX` terminators and 8-byte alignment; the `static_assert`s protect that ABI.
- Study notes: the repeated pattern is “array of `<start, end>` register pairs,” then higher-level grouping tables that tell the snapshot walker when and where to use each array.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gen7_2_0_snapshot.h`
- Purpose: Gen7.2.0 snapshot manifest, extending or overriding Gen7.0.0 coverage for newer hardware.
- Important symbols:
  - Same table families as 7.0.0, with updated `debugbus_blocks`, `shader_blocks`, GPU/GMU ranges, DBGC/RSCC/CPR/GPUCC/DPM leakage ranges, and cluster/SPTP mappings.
  - `gen7_2_0_clusters`, `gen7_2_0_sptp_clusters`, `gen7_2_0_reg_list`, `gen7_2_0_external_core_regs`.
- Dependencies: same snapshot framework types, plus explicit reuse of many `gen7_0_0_*` arrays where register coverage did not change.
- Integration role: per-silicon override layer for snapshot capture; this keeps the collector generic while encoding hardware differences as data.
- Risks:
  - Mixed reuse of 7.0.0 arrays and 7.2.0-specific arrays means correctness depends on knowing exactly which blocks stayed compatible.
  - These manifests are large enough that omissions are more likely than compile-time type errors.
- Study notes: compare this file against 7.0.0 to identify what changed in the hardware model: more slices, more debug blocks, wider GMU coverage, and some LPAC/SP tables with different ranges.

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/adreno_gen7_9_0_snapshot.h`
- Purpose: richer Gen7.9.0 snapshot manifest covering newer debug buses, external core state, CP indexed debug windows, and more detailed BR/BV/LPAC/SP/TPL1 partitions.
- Important symbols:
  - Debug bus definitions split across core/GX/CX (`gen7_9_0_debugbus_blocks`, `gen7_9_0_gbif_debugbus_blocks`, `gen7_9_0_cx_debugbus_blocks`).
  - Register manifests for GPU, GMU, GMUGX, CX misc, DBGC, CX DBGC, RSCC, CPR, DPM, leakage, ACD, GPUCC, ISENSE.
  - Fine-grained cluster and SPTP tables (`gen7_9_0_clusters`, `gen7_9_0_sptp_clusters`) and RB selector configs.
  - `gen7_9_0_cp_indexed_reg_list`: special indirect-register debug regions that must be read through address/data pairs instead of flat MMIO ranges.
- Dependencies: `a6xx_gpu_state.h` plus snapshot helper types such as `gen7_reg_list`, `gen7_cluster_registers`, `gen7_sptp_cluster_registers`, `a6xx_indexed_registers`.
- Integration role: this is the most feature-complete data source for Gen7 snapshot tooling; it captures not just base GPU/GMU state but also auxiliary power/clock/debug infrastructure.
- Risks:
  - Highest maintenance burden in this set: many near-duplicate per-pipe tables and several categories of external registers.
  - Indexed CP debug windows add another access mode; bugs there would silently corrupt crashdump fidelity.
- Study notes: the comments are useful here; they annotate block/pipeline/cluster intent. If studying snapshot architecture, this file shows the full model: flat ranges, pipe/cluster-specific ranges, selector-based sub-blocks, and indirect debug spaces.
