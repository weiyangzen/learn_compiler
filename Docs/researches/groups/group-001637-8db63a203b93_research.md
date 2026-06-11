## `sources/bpf-next/drivers/gpu/drm/drm_vblank.c`
- Purpose: core DRM vertical-blanking implementation. It owns vblank counters, timestamps, enable/disable refcounting, event delivery, wait ioctls, and timer-backed fallback behavior when hardware IRQs are absent.
- Important symbols/configuration: module params `vblankoffdelay` and `timestamp_precision_usec`; per-CRTC state in `struct drm_vblank_crtc`; counter/timestamp update path `store_vblank()`, `drm_update_vblank_count()`, `drm_vblank_count_and_time()`; public lifecycle APIs `drm_vblank_init()`, `drm_crtc_vblank_on/off/reset/restore()`, `drm_crtc_handle_vblank()`, `drm_crtc_vblank_get/put()`.
- Dependencies: driver hooks in `drm_crtc_funcs` (`enable_vblank`, `disable_vblank`, `get_vblank_counter`, `get_vblank_timestamp`) and helper hook `get_scanout_position`; internal worker/timer support from `drm_vblank_work.*`; DRM event, modeset, and trace infrastructure.
- Integration role: this is the synchronization backbone for pageflip/vblank UAPI and for atomic helpers. Drivers either supply real IRQ/timestamp support or use the timer path via `drm_crtc_vblank_start_timer()`/`cancel_timer()`.
- Risks: concurrency is central here. Correctness depends on strict lock ordering across `event_lock`, `vbl_lock`, and `vblank_time_lock`; stale or racy hardware counters can create jumps, so the code clamps/filters several cases. Event arming is explicitly unsafe if hardware can commit state before/after `drm_crtc_arm_vblank_event()`.
- Study notes: focus on the state machine around `enabled`, `refcount`, `inmodeset`, and `disable_immediate`; the UAPI paths are `drm_wait_vblank_ioctl()`, `drm_crtc_get_sequence_ioctl()`, and `drm_crtc_queue_sequence_ioctl()`.

## `sources/bpf-next/drivers/gpu/drm/drm_vblank_helper.c`
- Purpose: thin helper layer for drivers that want default atomic/vblank-timer behavior.
- Important symbols/configuration: `drm_crtc_vblank_atomic_flush()`, `drm_crtc_vblank_atomic_enable()`, `drm_crtc_vblank_atomic_disable()`, and timer helpers `drm_crtc_vblank_helper_enable_vblank_timer()`, `...disable_vblank_timer()`, `...get_vblank_timestamp_from_timer()`.
- Dependencies: core vblank APIs from `drm_vblank.c`, atomic state lookup via `drm_atomic_get_new_crtc_state()`, connector/CRTC helper vtables.
- Integration role: gives drivers prebuilt implementations for `atomic_flush`, `atomic_enable`, `atomic_disable`, and timer-based `enable_vblank`/`disable_vblank`/`get_vblank_timestamp`.
- Risks: `atomic_flush` only handles event emission; drivers still need correct hardware sequencing. Timer timestamp helper always succeeds and delegates to timer expiry, so accuracy is synthetic rather than hardware-derived.
- Study notes: this file is mostly glue; the real semantics live in `drm_vblank.c`.

## `sources/bpf-next/drivers/gpu/drm/drm_vblank_work.c`
- Purpose: deferred work facility keyed to a target vblank count, using RT-priority kthread workers for timing-sensitive display programming.
- Important symbols/configuration: `drm_vblank_work_schedule()`, `drm_vblank_work_cancel_sync()`, `drm_vblank_work_flush()`, `drm_vblank_work_flush_all()`, `drm_vblank_work_init()`, `drm_vblank_worker_init()`, plus internal handlers `drm_handle_vblank_works()` and `drm_vblank_cancel_pending_works()`.
- Dependencies: per-CRTC worker state in `struct drm_vblank_crtc`, vblank refs via `drm_vblank_get/put()`, kernel kthread work API, `event_lock` synchronization.
- Integration role: lets drivers queue work to execute after a specific vblank while preserving the vblank interrupt enable lifetime automatically.
- Risks: rescheduling/cancel paths are subtle; `work->cancelling`, `pending_work` list state, and queued worker execution can race. Cancellation while interrupts are being disabled is explicitly handled.
- Study notes: read together with `drm_handle_vblank()` in `drm_vblank.c`, since delivery of pending work happens directly from the vblank event path.

## `sources/bpf-next/drivers/gpu/drm/drm_vma_manager.c`
- Purpose: DRM VMA offset manager for assigning mmap-visible fake offsets and enforcing per-file access control to those offsets.
- Important symbols/configuration: manager lifecycle `drm_vma_offset_manager_init()/destroy()`, lookup `drm_vma_offset_lookup_locked()`, allocation `drm_vma_offset_add()/remove()`, access control `drm_vma_node_allow()`, `allow_once()`, `revoke()`, `is_allowed()`.
- Dependencies: `drm_mm` for interval allocation, rbtrees for file access lists, manager/node rwlocks.
- Integration role: backs GEM mmap offset allocation on a DRM device address_space and mediates which `drm_file` may map which node.
- Risks: API is page-based, not byte-based; misuse of units or using multiple managers on one address_space breaks mmap teardown assumptions. `allow_once()` is not refcounted, so revoke semantics differ from `allow()`.
- Study notes: the manager lock protects allocation metadata; callers still need independent object lifetime/refcounting around lookup results.

## `sources/bpf-next/drivers/gpu/drm/drm_writeback.c`
- Purpose: DRM writeback connector support, including property setup, connector/encoder initialization, job queueing, and out-fence signaling.
- Important symbols/configuration: property creation in `create_writeback_properties()` for `WRITEBACK_FB_ID`, `WRITEBACK_PIXEL_FORMATS`, `WRITEBACK_OUT_FENCE_PTR`; init paths `drm_writeback_connector_init()`, `..._init_with_encoder()`, `drmm_writeback_connector_init()`; job lifecycle `drm_writeback_set_fb()`, `drm_writeback_prepare_job()`, `drm_writeback_queue_job()`, `drm_writeback_signal_completion()`, `drm_writeback_get_out_fence()`.
- Dependencies: DRM connector/encoder/property core, `dma_fence`, workqueues, connector helper callbacks `prepare_writeback_job` and `cleanup_writeback_job`.
- Integration role: standardizes writeback connectors as atomic DRM objects and provides fence-backed completion signaling for writeback jobs.
- Risks: job completion ordering must match queue ordering exactly; the code assumes drivers call `drm_writeback_signal_completion()` once per queued job. Property deletion is device-global and shared via `mode_config`, so init/cleanup ordering matters.
- Study notes: framebuffer ownership is intentionally one-commit scoped; userspace must use out-fences to avoid undefined overlap with later commits.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/Kconfig`
- Purpose: build-time configuration for the etnaviv DRM driver and optional thermal throttling.
- Important symbols/configuration: `CONFIG_DRM_ETNAVIV` depends on `DRM` and `MMU`, selects `SHMEM`, `SYNC_FILE`, `TMPFS`, `WANT_DEV_COREDUMP`, `DRM_SCHED`, and optionally `CMA`/`DMA_CMA`; `CONFIG_DRM_ETNAVIV_THERMAL` defaults to `y` and selects `THERMAL`.
- Dependencies: kernel DRM, MMU, GEM/shmem-style memory, GPU scheduler, and optional thermal framework.
- Integration role: encodes the driver’s required kernel subsystems and optional throttling feature gate.
- Risks: the help text makes thermal throttling sound optional, but default is enabled and SoC safety depends on it.
- Study notes: this file shows etnaviv is render/GEM-oriented and expects devcoredump and scheduler support.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/Makefile`
- Purpose: object list and final module composition for etnaviv.
- Important symbols/configuration: `etnaviv-y` aggregates buffer, parser, cmdbuf, core driver, dump, GEM, GPU, IOMMU/MMU, perfmon, flop-reset, and scheduler objects; `obj-$(CONFIG_DRM_ETNAVIV) += etnaviv.o`.
- Dependencies: tied directly to `CONFIG_DRM_ETNAVIV`.
- Integration role: shows subsystem boundaries inside the driver and confirms `etnaviv_flop_reset.o` is now part of the main build.
- Risks: none in logic, but file order is a quick map of major implementation units.
- Study notes: useful as an index when tracing call flow from ioctl submission down to GPU execution.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/cmdstream.xml.h`
- Purpose: autogenerated FE command stream register/opcode definitions for Vivante command buffers.
- Important symbols/configuration: `FE_OPCODE_*`, `PRIMITIVE_TYPE_*`, and bitfield builders like `VIV_FE_LOAD_STATE_HEADER_COUNT(x)`, `VIV_FE_LINK_HEADER_PREFETCH(x)`, `VIV_FE_STALL_TOKEN_FROM/TO(x)`.
- Dependencies: used by etnaviv command construction/parsing code, notably `etnaviv_buffer.h`, `etnaviv_buffer.c`, and `etnaviv_cmd_parser.c`.
- Integration role: ABI-like hardware interface layer for GPU front-end commands.
- Risks: autogenerated constants must match actual hardware XML; consumers assume exact bit encodings. Manual edits are forbidden by design.
- Study notes: `*_MASK`, `*_SHIFT`, and helper macros define both emission and validation logic.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/common.xml.h`
- Purpose: autogenerated shared hardware constants for Vivante chips, including pipe IDs, sync recipients, chip models, and large feature/minor-feature bitfields.
- Important symbols/configuration: `PIPE_ID_*`, `SYNC_RECIPIENT_*`, `chipModel_*`, `chipFeatures_*`, `chipMinorFeatures*`.
- Dependencies: referenced across the driver for capability checks and command generation; visible consumers here include buffer submission and flop-reset logic.
- Integration role: central capability database for chip-specific branching.
- Risks: capability checks are only as good as the decoded feature bits; many conditionals depend on exact minor-feature flags.
- Study notes: this header is effectively the public hardware taxonomy used throughout etnaviv.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_buffer.c`
- Purpose: ring-buffer and command-buffer submission logic for programming the Vivante FE, including MMU/context switches, pipe switches, cache flushes, sync points, and return links.
- Important symbols/configuration: `etnaviv_buffer_init()`, `etnaviv_buffer_end()`, `etnaviv_sync_point_queue()`, `etnaviv_buffer_queue()`, helper routines `etnaviv_cmd_select_pipe()`, `etnaviv_buffer_replace_wait()`, `etnaviv_buffer_reserve()`, and MMUv2/PTA config emitters.
- Dependencies: command emission macros from `etnaviv_buffer.h`, cmdbuf VA translation via `etnaviv_cmdbuf_get_va()`, GPU/MMU identity and state, feature bits from `common.xml.h`, state register headers, and flop-reset support.
- Integration role: this is the hardware submission assembler between validated userspace cmdbufs and the persistent kernel ring.
- Risks: correctness depends on precise patching order in `etnaviv_buffer_replace_wait()` with memory barriers; ring wrap and link target calculations must stay consistent with the active MMU context. Pipe switch and MMU flush logic are tightly hardware-specific.
- Study notes: `need_flush`, `switch_context`, and `switch_mmu_context` drive most control flow; the “return target” pattern explains how submitted user cmdbufs rejoin the kernel ring.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_buffer.h`
- Purpose: inline command emission API for etnaviv FE command buffers.
- Important symbols/configuration: `OUT()`, `CMD_LOAD_STATE()`, `CMD_LOAD_STATES_START()`, `CMD_END()`, `CMD_WAIT()`, `CMD_LINK()`, `CMD_STALL()`, `CMD_SEM()`.
- Dependencies: uses `etnaviv_cmdbuf`, autogenerated FE/state headers, and Linux `BUG_ON`/alignment helpers.
- Integration role: all higher-level command construction in the driver funnels through these primitives.
- Risks: `OUT()` only checks `user_size >= size` before writing one dword, so callers must reserve/alignment-plan correctly. Misaligned command emission would corrupt FE parsing.
- Study notes: note the 64-bit alignment before most commands and the register-to-offset translation in `CMD_LOAD_STATE`.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_cmd_parser.c`
- Purpose: validates submitted command streams against a whitelist/blacklist model, especially around sensitive register state writes and relocations.
- Important symbols/configuration: `etnaviv_validate_init()` seeds `etnaviv_states` bitmap from `etnaviv_sensitive_states`; `etnaviv_cmd_validate_one()` walks FE commands; `etnaviv_validate_load_state()` checks `LOAD_STATE` ranges against relocation coverage.
- Dependencies: FE opcode/field macros from `cmdstream.xml.h`, userspace relocation metadata `drm_etnaviv_gem_submit_reloc`, GPU device logging.
- Integration role: security boundary between userspace-submitted command streams and privileged hardware programming.
- Risks: unsupported opcodes are rejected, but accepted opcode lengths come from a small static table plus special cases, so new hardware commands require parser updates. Relocation handling is subtle: relocations are only expected for sensitive states.
- Study notes: the validation model is “allowed only if sensitive writes are backed by reloc records”; non-sensitive relocations just warn once.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_cmdbuf.c`
- Purpose: suballocator for DMA-backed command buffers and helpers to map them into GPU IOVA space.
- Important symbols/configuration: suballocator constants `SUBALLOC_SIZE` 512 KiB and `SUBALLOC_GRANULE` 4 KiB; lifecycle `etnaviv_cmdbuf_suballoc_new()/destroy()`, map/unmap, per-buffer alloc/free `etnaviv_cmdbuf_init()/free()`, address helpers `etnaviv_cmdbuf_get_va()/get_pa()`.
- Dependencies: coherent/WC DMA allocation, bitmap region allocator, waitqueue backpressure, IOMMU helpers for suballoc VA mapping.
- Integration role: provides reusable backing storage for both the persistent ring and per-submit command buffers, with stable CPU and GPU addresses.
- Risks: allocation can block up to 10 seconds waiting for space. `order_base_2(ALIGN(size,...))` makes allocations power-of-two granule regions, so fragmentation behavior matters.
- Study notes: `ETNAVIV_SOFTPIN_START_ADDRESS` must exceed the suballoc size; that invariant is enforced with `BUILD_BUG_ON`.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_cmdbuf.h`
- Purpose: public declarations for etnaviv command-buffer objects and suballocator APIs.
- Important symbols/configuration: `struct etnaviv_cmdbuf` fields `suballoc`, `suballoc_offset`, `vaddr`, `size`, `user_size`; exported suballoc/map/address helper prototypes.
- Dependencies: forward declarations of MMU and VRAM mapping types plus `dma_addr_t`.
- Integration role: shared contract used by submission, dump, flop-reset, and MMU code.
- Risks: `user_size` is mutable command write position; many callers assume it is kept aligned and bounded externally.
- Study notes: the structure is intentionally small and points back to the suballocator instead of owning memory directly.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_drv.c`
- Purpose: top-level DRM/platform driver for etnaviv, including probe/bind, file open/close, debugfs, and ioctl dispatch.
- Important symbols/configuration: file hooks `etnaviv_open()`/`etnaviv_postclose()`, ioctl table `etnaviv_ioctls[]`, DRM driver descriptor `etnaviv_drm_driver`, component master ops `etnaviv_bind()`/`unbind()`, platform probe/remove, module init/exit.
- Dependencies: DRM core, GEM, PRIME, scheduler, OF/component framework, etnaviv GPU/MMU/GEM/perfmon subsystems.
- Integration role: ties per-GPU component devices into one DRM render driver, allocates shared private state, and exposes userspace ioctls.
- Risks: `etnaviv_open()` allocates an xarray context ID before MMU context init, but on MMU init failure it jumps to `out_free` without erasing the allocated xarray entry. That looks like a resource leak in the visible code. DMA mask assumptions are also critical because command buffers and page tables must stay addressable by hardware.
- Study notes: debugfs helpers are a good runtime map of internals (`gpu`, `gem`, `mm`, `mmu`, `ring`); module init calls `etnaviv_validate_init()` before registering drivers.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_drv.h`
- Purpose: shared etnaviv driver-private types, cross-module prototypes, and small helpers.
- Important symbols/configuration: `ETNAVIV_SOFTPIN_START_ADDRESS`, `struct etnaviv_file_private`, `struct etnaviv_drm_private`, submit/validation/buffer function prototypes, `size_vstruct()`, and `etnaviv_timeout_to_jiffies()`.
- Dependencies: DRM core/GEM/UAPI `drm/etnaviv_drm.h`, GPU scheduler, xarray, timing helpers.
- Integration role: central header connecting DRM-private state with GEM, GPU submission, MMU, and ioctl code.
- Risks: `etnaviv_timeout_to_jiffies()` translates monotonic absolute times to jiffies; callers must pass CLOCK_MONOTONIC-based deadlines, as documented.
- Study notes: `struct etnaviv_drm_private` shows the major shared resources: GPU array, command-buffer suballocator, MMU global, active contexts, GEM list, and flop-reset buffer.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_dump.c`
- Purpose: devcoredump generation for GPU hangs/failures, capturing registers, MMU state, ring/cmd buffers, and active BO contents.
- Important symbols/configuration: module param `dump_core`; dump layout helpers `etnaviv_core_dump_header()`, `..._registers()`, `..._mmu()`, `..._mem()`; top-level `etnaviv_core_dump()`.
- Dependencies: devcoredump, MMU dump helpers, GEM page/vmap access, scheduler submit object, state register headers.
- Integration role: postmortem diagnostics path for etnaviv GPU failures.
- Risks: dump is one-shot unless manually re-armed by rewriting `dump_core`; large dumps allocate with `__vmalloc(GFP_NOWAIT)` and may fail under pressure. BO copying depends on page/vmap availability at dump time.
- Study notes: object headers carry type, file offsets/sizes, optional IOVA, and BOMAP metadata; the file ends with an `ETDUMP_BUF_END` marker.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_dump.h`
- Purpose: dump file format definitions for etnaviv devcoredumps.
- Important symbols/configuration: enum tags `ETDUMP_BUF_*`, magic `ETDUMP_MAGIC`, `struct etnaviv_dump_object_header`, and `struct etnaviv_dump_registers`.
- Dependencies: consumed by dump producer code; potentially by offline parsers, though none are shown here.
- Integration role: on-disk/in-memory schema for etnaviv crash dumps.
- Risks: format evolution must preserve parser expectations; headers encode little-endian fields explicitly.
- Study notes: `data[2]` in the header is generic per-object auxiliary storage, used in `etnaviv_dump.c` for BOMAP offsets.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_flop_reset.c`
- Purpose: new chip-specific “PPU flop reset” workaround path that emits a compute-style shader job to reset/unstick affected hardware.
- Important symbols/configuration: module param `force_flop_reset`; hardware match table `etnaviv_flop_reset_db`; decision API `etnaviv_flop_reset_ppu_require()`; persistent payload init `etnaviv_flop_reset_ppu_init()`; runtime emission `etnaviv_flop_reset_ppu_run()`.
- Dependencies: command emission helpers, cmdbuf allocation, GPU identity/features, 3D state register header, driver-private persistent suballoc buffer.
- Integration role: `etnaviv_buffer_init()` can inject this sequence into the kernel ring before normal wait/link setup when the chip match or force flag says it is needed.
- Risks: this is highly hardware-specific and uses hardcoded shader instructions plus fixed image dimensions/offsets. It assumes `PIPE_3D` availability and valid MMU mapping for the persistent payload.
- Study notes: the persistent buffer packs input image, output image, and shader code into one cmdbuf allocation; the command sequence programs OpenCL-like state via `VIVS_CL_*` and `VIVS_PS_*` registers.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_flop_reset.h`
- Purpose: public declarations for the flop-reset workaround.
- Important symbols/configuration: `etnaviv_flop_reset_ppu_require()`, `..._init()`, `..._run()`.
- Dependencies: forward declarations of chip identity, driver private state, and GPU.
- Integration role: lets core driver init allocate persistent workaround data and lets buffer submission inject the workaround conditionally.
- Risks: tiny API surface, but it introduces a new long-lived driver-private buffer dependency.
- Study notes: presence of `init` and `run` split mirrors the persistent-buffer design in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem.c`
- Purpose: core GEM/BO implementation for etnaviv: shmem and userptr backing, page pinning, sg-table management, mmap, CPU cache sync, IOMMU mapping bookkeeping, and object lifetime.
- Important symbols/configuration: page lifecycle `etnaviv_gem_get_pages()/put_pages()`, mmap/fault path `etnaviv_gem_mmap_offset()`, `etnaviv_gem_fault()`, VRAM mapping API `etnaviv_gem_mapping_get()/unreference()`, CPU sync `etnaviv_gem_cpu_prep()/fini()`, constructors `etnaviv_gem_new_handle()`, `etnaviv_gem_new_private()`, `etnaviv_gem_new_userptr()`, destructor `etnaviv_gem_free_object()`.
- Dependencies: DRM GEM/shmem/prime helpers, DMA API, reservation objects, IOMMU mapping layer, driver-private GEM object list.
- Integration role: this is the memory-management center for userspace-visible buffers and GPU address-space mappings.
- Risks: comments around `dma_unmap_sgtable()` highlight cache-line corruption hazards if CPU/device access overlaps incorrectly. `etnaviv_gem_prime_pin()` ignores the return value from `etnaviv_gem_get_pages()`, which may hide failures for non-imported BOs. Userptr BOs are non-mmapable and tied to `current->mm`.
- Study notes: mapping reuse and “reaped mapping” recovery in `etnaviv_gem_mapping_get()` are important for MMU behavior; cached vs WC vs uncached affects both mmap pgprot and CPU sync rules.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem.h`
- Purpose: etnaviv GEM private type definitions and submission object layout.
- Important symbols/configuration: `struct etnaviv_gem_object`, `struct etnaviv_vram_mapping`, `struct etnaviv_gem_ops`, `struct etnaviv_gem_submit`, `struct etnaviv_gem_submit_bo`, `is_active()`, `MAX_CMDS`.
- Dependencies: DRM GEM base types, DMA reservation, command buffers, driver-private context/MMU types.
- Integration role: shared type contract between GEM allocation, MMU mapping, scheduler submission, and dump/debug paths.
- Risks: `struct etnaviv_gem_submit` ends with a flexible array `bos[]`; callers must size allocations correctly. `gpu_active` is only an atomic flag/count, so detailed execution ownership is elsewhere.
- Study notes: `etnaviv_gem_submit` is the per-ioctl bundle tying together scheduler job, cmdbuf, BO mappings, PM requests, and fence state.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem_prime.c`
- Purpose: PRIME dma-buf import/export support for etnaviv GEM objects.
- Important symbols/configuration: export helpers `etnaviv_gem_prime_get_sg_table()`, `..._vmap()`, `..._pin()`, `..._unpin()`; import path `etnaviv_gem_prime_import_sg_table()`; imported-object ops `etnaviv_gem_prime_release()`, `..._vmap_impl()`, `..._mmap_obj()`.
- Dependencies: DRM PRIME helpers, dma-buf API, generic etnaviv GEM infrastructure.
- Integration role: bridges etnaviv BOs with shared dma-buf memory from other subsystems/drivers.
- Risks: imported objects use a distinct release path and do not own pinned pages; mixing imported and native semantics would be wrong. `etnaviv_gem_prime_pin()` for native BOs also ignores `etnaviv_gem_get_pages()` failures.
- Study notes: imported objects are created as private ETNA_BO_WC GEM objects, then populated from the supplied `sg_table` and page array.
