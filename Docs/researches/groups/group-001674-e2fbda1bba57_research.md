## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/huge_pages.c`
Purpose: selftests for i915 huge-page behavior across mock and live GEM objects, PPGTT bindings, LMEM/SMEM backends, shrink paths, and 4K/64K/2M page-size selection.
Key symbols: `hugepage_ctx()` forces `vm->scrub_64K`; `huge_pages_object()` and `fake_huge_pages_object()` build real/fake objects with custom `drm_i915_gem_object_ops`; `igt_check_page_sizes()` is the main invariant checker for `sg`, `phys`, and GTT page sizes; `igt_write_huge()` and `__igt_write_huge()` validate GPU writes plus CPU readback.
Dependencies/integration: heavy use of GEM page pinning, VMA creation/pinning, runtime page-size capability masks (`RUNTIME_INFO(i915)->page_sizes`), LMEM regions, shrinker paths, and helper utilities from `igt_gem_utils` and `mock_context`.
Risks/study notes: many tests mutate object internals directly (`obj->mm.page_sizes.sg`, `obj->mm.page_mask`), so invariants depend on low-level mapping code staying consistent; Gen12.55+ PS64 behavior changes expected 64K results; shrink tests depend on swap availability and THP mount support; fake page providers model DMA/page-size metadata without backing real pages, so they target mapping logic rather than physical allocation correctness.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_client_blt.c`
Purpose: validates client BLT copy behavior across linear/X/Y-tiled buffers, including fast-blit vs legacy BLT commands, swizzling, and relocation of buffers within the GTT.
Key symbols: `linear_x_y_to_ftiled_pos()` models XeHP+ Tile4/F layout; `prepare_blit()` emits either `GEN9_XY_FAST_COPY_BLT_CMD` or `XY_SRC_COPY_BLT_CMD`; `tiled_offset()` computes expected CPU-visible layout; `verify_buffer()` checks data landed at the expected tiled offset.
Dependencies/integration: uses BLT engine MMIO programming, batch construction in mapped internal objects, `intel_context_create_request()`, `emit_bb_start()`, `igt_vma_move_to_active_unlocked()`, and random engine/buffer placement.
Risks/study notes: correctness hinges on manually encoded tiling/swizzle formulas matching hardware generations; `fastblit_supports_x_tiling()` gates a subtle display-dependent Xe path; failures can come from addressing, swizzle, relocation, or engine execution, so `verify_buffer()` plus logged tiling mode are the main debugging anchors.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_coherency.c`
Purpose: cross-domain coherency test for CPU, GGTT, WC, and GPU writes/reads against a single-page internal GEM object.
Key symbols: per-domain accessors `cpu_set/get`, `gtt_set/get`, `wc_set/get`, `gpu_set`; `igt_coherency_mode[]` enumerates allowed mode combinations with capability predicates.
Dependencies/integration: exercises `i915_gem_object_prepare_read/write`, domain transitions (`set_to_gtt_domain`, `set_to_wc_domain`), GGTT pin+iomap, WC mappings, and MI store-dword command emission on a randomly chosen engine.
Risks/study notes: test assumes cache-domain APIs fully serialize visibility; `gpu` is write-only in the matrix, so stale-write overwrite/read combinations are the key signal; failures narrow to domain-transition or flushing bugs rather than content-generation bugs because offsets/values are randomized but simple.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_context.c`
Purpose: live context selftests covering context switch throughput, parallel switching, per-context VM isolation, read-only mappings, shared vs separate address spaces, and SSEU reconfiguration.
Key symbols: `live_nop_switch()` measures empty request/context-switch latency; `live_parallel_switch()` runs per-engine kthread workers; `gpu_fill()`/`cpu_check()` validate huge-object addressing through distinct contexts; SSEU helpers (`emit_rpcs_query`, `__sseu_test`, `__check_rpcs`) validate slice-count programming; `igt_vm_isolation()` probes scratch-page isolation.
Dependencies/integration: depends on `mock_context` helpers, huge fake GEM objects, request throttling, engine PM/reset helpers, spinner infrastructure, register readback batches, and VM scratch behavior.
Risks/study notes: several tests intentionally stress lifetime and request ordering; `throttle()` limits outstanding requests and is important to avoid false failures from queue depth; SSEU tests are gen9+ and reset-sensitive; VM-isolation logic assumes scratch mappings are distinct and unobstructed at random offsets.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_dmabuf.c`
Purpose: mock/live dma-buf import/export tests for self-import, cross-object import within the same driver, LMEM-only failure semantics, attachment mapping, vmap, and ownership/lifetime behavior.
Key symbols: `igt_dmabuf_export`, `igt_dmabuf_import_self`, `igt_dmabuf_import_same_driver[_lmem|_smem|_lmem_smem]`, `verify_access()` for GPU-write/native-read validation, `force_different_devices` to force non-reuse paths.
Dependencies/integration: uses PRIME hooks (`i915_gem_prime_export/import`), dma-buf attach/map/wait APIs, mock dma-bufs, memory-region-aware object creation, and GEM engine helpers for GPU writes.
Risks/study notes: same-driver import is sensitive to whether the object can remain/reach SMEM; LMEM-only import is expected to fail with `-EOPNOTSUPP`; the `if (0)` block documents intentionally untested direct imported-object mapping; `verify_access()` is the strongest end-to-end integration check here.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_migrate.c`
Purpose: live tests for memory-region migration between LMEM and SMEM, including create-time placement, explicit migration correctness, fallback/error-path behavior, and async unbind during migration.
Key symbols: `igt_create_migrate()` validates content across `i915_gem_object_migrate()`; `lmem_pages_migrate_one()` toggles backing region; `__igt_lmem_pages_migrate()` performs repeated migrate/wait/check cycles; `igt_lmem_pages_failsafe_migrate()` and `igt_lmem_async_migrate()` inject simulated GPU/allocation failures.
Dependencies/integration: uses TTM migration hooks, `intel_migrate_clear`, request fences in object reservations, spinner-based dependency chains, PPGTT binding, and GT reset/wedge handling.
Risks/study notes: failure-mode tests intentionally wedge GTs and then verify/reset them; `ban_memcpy` distinguishes hard failure from CPU-copy fallback; async migration correctness is inferred from not blocking behind a non-preemptible spinner plus final content checks.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_mman.c`
Purpose: broad mmap/GGTT-memory-management selftests for partial tiling views, mmap offset exhaustion, mmap read/write correctness across mapping types, page-fault-driven migration, access via `access_process_vm`, revoke semantics, and GPU execution from mmap’d memory.
Key symbols: tiling helpers `tiled_offset`, `check_partial_mapping(s)`; mmap helpers `__igt_mmap`, `__igt_mmap_access`, `__igt_mmap_gpu`, `__igt_mmap_revoke`; migration fault test `__igt_mmap_migrate()` with flags controlling topdown placement, fill pressure, evictability, unfaultable expectations, and simulated GPU failure.
Dependencies/integration: touches GGTT partial views, fencing/tiling setup, mmap offset manager internals, retire worker control, TTM-backed visible-memory sizing, migration fault handling, and current task `mm`.
Risks/study notes: this file mixes many subsystems and intentionally manipulates resource pressure; `IGT_MMAP_MIGRATE_FAIL_GPU` expects GT wedging and object unknown-state; partial-tiling checks rely on manual swizzle math and are sensitive to hardware quirks like bit17 swizzle and pin-swizzled-pages.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_object.c`
Purpose: basic object-creation smoke tests plus a live test for huge fake GEM objects whose logical size exceeds physical backing.
Key symbols: `igt_gem_object()` checks shmem object creation; `igt_gem_huge()` uses `huge_gem_object()` and verifies page lookup wraps modulo the real page count.
Dependencies/integration: depends on mock device creation and the huge-object helper implementation exposed elsewhere.
Risks/study notes: intentionally minimal; `igt_gem_huge()` is mainly validating the helper’s page-index remapping contract rather than generic GEM behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/i915_gem_phys.c`
Purpose: mock test of the legacy “phys object” path that converts a shmem object into contiguous physical backing.
Key symbols: `mock_phys_object()` checks `i915_gem_object_attach_phys()`, loss of `struct page` backing, pages being pinned, and dirtying via GTT domain transition.
Dependencies/integration: relies on shmem GEM object creation and the phys attach API on a mock device.
Risks/study notes: narrow coverage but useful because phys objects have unusual ownership/copyback semantics; the post-attach `set_to_gtt_domain()` is there to force a dirty/copyback-relevant state.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/igt_gem_utils.c`
Purpose: shared selftest helpers for allocating requests from a GEM context and generating GPU store-dword batches.
Key symbols: `igt_request_alloc()` resolves/pins an engine context then creates a request; `igt_emit_store_dw()` builds an internal batch object encoding repeated store-dword commands; `igt_gpu_fill_dw()` submits that batch against a target VMA and marks batch/target active.
Dependencies/integration: depends on request creation, VMA pinning, engine `emit_bb_start`, chipset flush, and generation-specific MI command encodings.
Risks/study notes: helper assumes caller already pinned target VMA for `igt_gpu_fill_dw()`; address encoding changes at gen4/gen8 boundaries are explicit here, so many higher-level tests transitively rely on this file for correct GPU write behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/igt_gem_utils.h`
Purpose: declarations for selftest GEM helpers and a small unlocked wrapper for moving a VMA to active.
Key symbols: prototypes for `igt_request_alloc`, `igt_emit_store_dw`, `igt_gpu_fill_dw`; inline `igt_vma_move_to_active_unlocked()` wraps VMA lock/unlock around `i915_vma_move_to_active`.
Dependencies/integration: thin interface consumed by multiple selftest files to avoid duplicating request/batch logic.
Risks/study notes: the inline wrapper documents the expected lock boundary for callers that do not already hold the VMA lock.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_context.c`
Purpose: constructors/helpers for mock, live, and kernel GEM contexts used throughout selftests.
Key symbols: `mock_context()` manually allocates a context and optionally a mock PPGTT; `live_context()` creates a real file-backed context and registers it in `context_xa`; `kernel_context()` creates an unbannable persistent context optionally sharing a supplied VM.
Dependencies/integration: depends on `proto_context_create`, `i915_gem_create_context`, default engine population, mock PPGTT creation, and file-private context registration.
Risks/study notes: `live_context()` differs from `kernel_context()` in file registration and lifetime semantics; many tests assume these helpers set `no_error_capture` and persistence to minimize unrelated teardown or capture behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_context.h`
Purpose: header exposing mock/live/kernel context helpers for selftests.
Key symbols: declarations for `mock_init_contexts`, `mock_context`, `live_context`, `kernel_context`, and close helpers.
Dependencies/integration: included by multiple selftest sources to standardize context setup.
Risks/study notes: no logic; useful as the map of supported context-construction modes in this subset.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_dmabuf.c`
Purpose: in-memory mock dma-buf exporter used by dma-buf selftests.
Key symbols: `mock_map_dma_buf()` builds and DMA-maps an `sg_table`; `mock_dmabuf_vmap/vunmap()` map pages with `vm_map_ram`; `mock_dmabuf_release()` drops held pages; internal `mock_dmabuf()` allocates pages and exports a dma-buf.
Dependencies/integration: implements `dma_buf_ops` sufficient for map/unmap/vmap/vunmap testing.
Risks/study notes: `.mmap` deliberately returns `-ENODEV`; the exported object is page-backed only and does not simulate more exotic importer/exporter behavior; DMA mapping failures unwind through sg-table cleanup paths that selftests implicitly exercise.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_dmabuf.h`
Purpose: lightweight definition of the mock dma-buf payload object.
Key symbols: `struct mock_dmabuf { int npages; struct page *pages[]; }` and `to_mock()` cast helper.
Dependencies/integration: shared between mock dma-buf implementation and tests.
Risks/study notes: minimal, but the flexible-array layout explains why the C file uses `kmalloc_flex`.

## `sources/bpf-next/drivers/gpu/drm/i915/gem/selftests/mock_gem_object.h`
Purpose: tiny wrapper type for a mock GEM object embedding `drm_i915_gem_object`.
Key symbols: `struct mock_object { struct drm_i915_gem_object base; }`.
Dependencies/integration: type placeholder for mock-object code elsewhere.
Risks/study notes: no behavior here; relevant mainly for understanding type casts in neighboring mock code.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen2_engine_cs.c`
Purpose: low-level command streamer helpers for gen2/gen4/gen5 engines: flush emission, breadcrumb emission, batch-buffer start, and IRQ mask programming.
Key symbols: `gen2_emit_flush`, `gen4_emit_flush_rcs/vcs`; `__gen2_emit_breadcrumb()` with gen2/gen5 variants; `i830_emit_bb_start`, `gen2_emit_bb_start`, `gen4_emit_bb_start`; `gen2_irq_enable/disable`, `gen5_irq_enable/disable`.
Dependencies/integration: writes MI commands directly via `intel_ring_begin/advance`, uses GT scratch/HWS addresses, and manipulates engine/global interrupt mask registers.
Risks/study notes: many routines encode hardware workarounds explicitly, especially `gen4_emit_flush_rcs()` and i830 TLB-eviction logic; batch-start security bits vary by generation, so ABI-visible execution semantics depend on these helpers.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen2_engine_cs.h`
Purpose: declarations for gen2/gen4/gen5 engine command-streamer helpers.
Key symbols: flush, breadcrumb, batch-start, and IRQ enable/disable prototypes.
Dependencies/integration: included by engine initialization code needing generation-specific function tables.
Risks/study notes: header reflects the public surface of the older-engine backend in this subset.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_engine_cs.c`
Purpose: generation 6/7/HSW engine command-streamer backend for flushes, breadcrumbs, batch start, and IRQ control, including several PIPE_CONTROL workarounds.
Key symbols: `gen6_emit_post_sync_nonzero_flush()` is the SNB workaround core; `gen6_emit_flush_rcs`, `gen6_emit_flush_xcs/vcs`, `gen7_emit_flush_rcs`; breadcrumb emitters for RCS/XCS; `gen6_emit_bb_start` and `hsw_emit_bb_start`; IRQ mask helpers.
Dependencies/integration: relies on PIPE_CONTROL, MI_FLUSH_DW, engine scratch offsets, ring submission helpers, and GT/PM IRQ masking.
Risks/study notes: this file is workaround-heavy and hardware-ordering-sensitive; invalidation often requires post-sync writes and CS stalls; HSW batch-start security bits differ from gen6; many higher layers assume these helpers correctly serialize cache/TLB state before seqno writes.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_engine_cs.h`
Purpose: declarations for gen6/gen7/HSW engine command-streamer functions.
Key symbols: prototypes for flush, breadcrumb, batch-start, and IRQ helpers; includes `intel_gpu_commands.h`.
Dependencies/integration: interface used when wiring engine ops for these generations.
Risks/study notes: no implementation, but it shows the gen6/gen7 split between RCS and XCS/VCS paths.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_ppgtt.c`
Purpose: implementation of gen6-style PPGTT page-table management, including PDE writes in GGTT space, scratch setup, VA allocation, PTE insertion/clearing, PD binding, pinning, and teardown.
Key symbols: `gen6_write_pde`, `gen6_ppgtt_clear_range`, `gen6_ppgtt_insert_entries`, `gen6_flush_pd`, `gen6_alloc_va_range`, `gen6_ppgtt_init_scratch`, `gen6_ppgtt_pin/unpin`, `gen6_ppgtt_create`.
Dependencies/integration: depends on generic VM/PT allocators, GGTT scratch space, runtime PM during PD flush, VMA ops override (`pd_vma_ops`) for PD object binding, and generation-specific PTE/PDE encodings.
Risks/study notes: comments call out an important hardware limitation: PDEs cannot be removed live, only PTEs reset to scratch; `scan_for_unused_pt` defers PT freeing until PD unbind; PD is represented by a dummy internal GEM object whose VMA in GGTT anchors the hardware-visible PDE array.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_ppgtt.h`
Purpose: type/macros/prototypes for gen6 PPGTT.
Key symbols: `struct gen6_ppgtt`, index/count helpers, `gen6_for_each_pde` and `gen6_for_all_pdes`, plus pin/create/enable prototypes.
Dependencies/integration: supports the C implementation and callers that need safe typed access to `struct gen6_ppgtt`.
Risks/study notes: macro iteration mutates `start`/`length`, which is explicitly documented and worth watching during maintenance.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen6_renderstate.c`
Purpose: generated static “null state” batch and relocation table for gen6 renderstate initialization.
Key symbols: `gen6_null_state_relocs`, `gen6_null_state_batch`, `RO_RENDERSTATE(6)`.
Dependencies/integration: feeds the renderstate loader via `intel_renderstate.h` macros.
Risks/study notes: data-only file; any issue is likely relocation offsets or stale generated command streams rather than control-flow bugs.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen7_renderclear.c`
Purpose: builds a batch buffer that clears thread-local GPR residue on gen7/HSW by running a media pipeline kernel across enough threads to saturate hardware.
Key symbols: `batch_vals` sizing logic in `batch_get_defaults()`; batch builders (`gen7_fill_surface_state`, `gen7_fill_binding_table`, `gen7_fill_interface_descriptor`); emitters for SBA/VFE/IDL/media objects; `gen7_setup_clear_gpr_bb()` as the public entry.
Dependencies/integration: includes precompiled clear kernels (`ivb_clear_kernel.c`, `hsw_clear_kernel.c`), emits media pipeline commands into a mapped VMA, and uses engine-specific thread-count defaults based on GT level.
Risks/study notes: layout is offset-sensitive and uses manual chunk allocators; correctness depends on the hardcoded surface/kernel layout and primitive count being sufficient to touch every HW thread.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen7_renderclear.h`
Purpose: declaration for generating the gen7 render-clear batch buffer.
Key symbols: `gen7_setup_clear_gpr_bb()`.
Dependencies/integration: consumed by code that allocates/populates the clear-GPR batch.
Risks/study notes: tiny interface header; main study value is locating the public entrypoint.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/gen7_renderstate.c`
Purpose: generated static “null state” batch and relocation table for gen7 renderstate initialization.
Key symbols: `gen7_null_state_relocs`, `gen7_null_state_batch`, `RO_RENDERSTATE(7)`.
Dependencies/integration: same role as the gen6 renderstate file but for gen7 command/state programming.
Risks/study notes: data-driven initialization blob; review typically focuses on relocation positions and generator provenance rather than handwritten logic.
