## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-params.c`
Purpose: builds the IPU3 CSS parameter payloads that firmware consumes while streaming. This file is the main “ABI packer” for scaler/output-system configuration, 3A/statistics accelerator schedules, late-bound ISP memories, and default GDC warp tables.

Important symbols/configuration:
- `struct imgu_css_scaler_info` carries computed scaler phase/padding/crop state reused across OSYS stripe calculations.
- `imgu_css_scaler_setup_lut()`, `imgu_css_scaler_calc()`, and helpers derive scaler coefficient LUTs, `phase_step`, padding, crop, and output dimensions from input/target sizes.
- `imgu_css_osys_calc_frame_and_stripe_params()` and `imgu_css_osys_calc()` translate pipe formats/resolutions into `imgu_abi_osys_config`, formatter params, scaler params, stripe boundaries, and block/chunk sizes.
- `imgu_css_shd_ops_calc()` and `imgu_css_acc_process_lines()` generate firmware operation lists for SHD/AF/AWB/AWB_FR accelerators, respecting per-set capacity limits and handshake sequencing.
- `imgu_css_cfg_acc()` is the top-level accelerator config builder. It merges user overrides (`use` flags), previous params, and defaults, then computes stripe-dependent AE/AWB/AF/AWB_FR layout, BDS config, ANR bounds, DVS disablement, etc.
- `imgu_css_cfg_copy()`, `imgu_css_cfg_vmem0()`, and `imgu_css_cfg_dmem0()` fill late-binding ISP parameter memories using firmware memory-offset metadata.
- `imgu_css_cfg_gdc_table()` synthesizes a unity warp table for GDC/DVS.

Dependencies:
- Strongly tied to ABI/firmware structs and offsets from `ipu3-css-fw.h`, `ipu3-css.h`, `ipu3-css-params.h`, and constant tables/defaults from `ipu3-tables.h`.
- Consumes runtime pipe state from `struct imgu_css`/`struct imgu_css_pipe` and writes directly into ABI structs like `imgu_abi_acc_param`, `imgu_abi_osys_config`, and GDC warp params.

Integration role:
- Called by `imgu_css_set_parameters()` in `ipu3-css.c` to populate the current parameter set before it is queued to firmware.
- Central bridge between V4L2/user-facing parameters and firmware-visible binary memory layout.

Risks:
- Very alignment-sensitive; many branches rely on hardware granularity (`IPU3_UAPI_ISP_VEC_ELEMS`, block widths, stripe overlaps, crop limits). Small mistakes can silently corrupt stripe output or hang formatter/scaler hardware.
- Several loops/searches assume firmware/hardware constraints are satisfiable; failures return `-EINVAL`, but debugging why a configuration is rejected will be difficult.
- `imgu_css_cfg_vmem0()` appears to initialize `xnr_vmem` only at index `i = IPU3_UAPI_ISP_TNR3_VMEM_LEN`, not across the full table, which is worth re-checking against the ABI.
- Stripe split logic contains hardware workarounds and asymmetric luma/chroma correction; this is fragile code for refactors.

Study notes:
- Read this as four layers: scaler math, OSYS striping, 3A operation scheduling, then top-level parameter merge/defaulting.
- The most important mental model is that runtime params are not generic structs; they are firmware ABI images whose fields must match exact hardware expectations.

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-params.h`
Purpose: public declarations for the parameter-construction entry points used by the CSS runtime.

Important symbols/configuration:
- Exposes `imgu_css_cfg_acc()`, `imgu_css_cfg_vmem0()`, `imgu_css_cfg_dmem0()`, and `imgu_css_cfg_gdc_table()`.

Dependencies:
- Depends on types declared elsewhere (`struct imgu_css`, `struct ipu3_uapi_flags`, ABI param structs), but intentionally keeps this header minimal.

Integration role:
- Included by `ipu3-css.c` so streaming code can build/update accelerator clusters and late-bound ISP memories.

Risks:
- No local includes or forward declarations beyond function signatures, so type completeness depends on includer order.

Study notes:
- This header marks the functional seam between “parameter synthesis” and “streaming/runtime orchestration”.

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-pool.c`
Purpose: implements a tiny circular pool of DMA-backed parameter buffers so CSS can keep multiple in-flight parameter sets and auxiliary blobs without reallocating on every frame.

Important symbols/configuration:
- `imgu_css_dma_buffer_resize()` frees/reallocates a DMA map if the existing allocation is too small.
- `imgu_css_pool_init()` preallocates `IPU3_CSS_POOL_SIZE` entries; `size == 0` creates logical slots with null mappings.
- `imgu_css_pool_get()` advances to the next slot and marks it valid; `imgu_css_pool_put()` undoes that reservation.
- `imgu_css_pool_last()` fetches the `n`th most recent valid map, returning a static zeroed `null_map` if absent.

Dependencies:
- Uses `imgu_dmamap_alloc()` / `imgu_dmamap_free()` from `ipu3-dmamap.c`.
- Relies on pool/layout definitions from `ipu3-css-pool.h`.

Integration role:
- Used heavily by `imgu_css_set_parameters()` and pipeline init/cleanup to manage rolling parameter sets, GDC tables, obgrid blobs, and late-bound ISP memories.

Risks:
- `imgu_css_pool_get()` always recycles the oldest slot with no reference counting; correctness depends on firmware no longer needing overwritten entries.
- `imgu_css_dma_buffer_resize()` destroys the old buffer before allocating the new one; resize failure loses previous contents.

Study notes:
- The pool is a simple ring, not a general allocator. The design assumes a bounded number of in-flight CSS parameter blobs.

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-pool.h`
Purpose: defines the DMA map object and fixed-size ring pool used across CSS parameter/buffer management.

Important symbols/configuration:
- `IPU3_CSS_POOL_SIZE` is `4`.
- `struct imgu_css_map` stores buffer size, CPU VA, IOVA/DMA address, and backing pages.
- `struct imgu_css_pool` stores four `{ param, valid }` entries plus `last`.

Dependencies:
- Uses kernel types like `dma_addr_t`, `struct page`, `bool`, `u32`.

Integration role:
- Shared by CSS core, parameter code, and DMA mapping helpers as the common representation for mapped firmware-visible memory.

Risks:
- Header guard name `__IPU3_UTIL_H` is generic and not obviously tied to this file.
- `imgu_css_pool_last()` prototype names the second parameter `last`, but implementation uses it as an index distance `n`; minor naming mismatch.

Study notes:
- `imgu_css_map` is the foundational memory handle for almost every firmware-facing object in this subset.

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css.c`
Purpose: top-level CSS runtime: format negotiation, firmware/binary selection, hardware bring-up/teardown, queue/event transport with SP firmware, per-pipeline allocation, and parameter submission.

Important symbols/configuration:
- Static format table `imgu_css_formats[]` maps V4L2 pixel formats to CSS ABI frame formats, Bayer orders, alignments, and queue eligibility.
- `imgu_css_queue_init()` normalizes queue formats, computes padded width/`sizeimage`, and attaches a supported CSS format descriptor.
- Hardware lifecycle: `imgu_css_set_powerup()`, `imgu_css_set_powerdown()`, `imgu_css_hw_init()`, `imgu_css_hw_start()`, `imgu_css_hw_stop()`, `imgu_css_hw_enable_irq()`, `imgu_css_irq_ack()`.
- Pipeline lifecycle: `imgu_css_binary_preallocate()`, `imgu_css_binary_setup()`, `imgu_css_pipeline_init()`, `imgu_css_start_streaming()`, `imgu_css_stop_streaming()`.
- Queue/event transport: `imgu_css_queue_pos()`, `imgu_css_queue_data()`, `imgu_css_dequeue_data()`, `imgu_css_buf_queue()`, `imgu_css_buf_dequeue()`.
- Format/binary selection: `imgu_css_find_binary()`, `imgu_css_fmt_try()`, `imgu_css_fmt_set()`, `imgu_css_meta_fmt_set()`.
- Parameter submission: `imgu_css_set_parameters()` builds or reuses pooled parameter blobs and enqueues them to firmware queue A.

Dependencies:
- Directly depends on firmware metadata (`ipu3-css-fw.h`), parameter builders (`ipu3-css-params.h`), DMA mapping (`ipu3-dmamap.h`), shared structs/constants (`ipu3-css.h`, `ipu3.h`, `ipu3-tables.h`), and ABI layouts from those headers.
- Talks directly to MMIO registers through `readl`/`writel` and firmware DMEM/XMEM layouts.

Integration role:
- This is the central orchestrator for the IPU3 CSS subsystem in this subset. Other files mostly supply memory mapping or parameter synthesis that this file schedules and queues.

Risks:
- `imgu_css_queue_empty()` initializes `ret` to `false` and then `ret &= ...`, so it always returns `false`; likely a logic bug.
- `imgu_css_start_streaming()` partially initializes binaries/pipelines before failure cleanup; correctness depends on cleanup paths staying symmetric.
- Ring queue protocol with firmware is strict; queue full/empty cases are common failure modes and hard to debug.
- Binary selection is conservative and resolution-heavy; capability mismatches surface only as `-EINVAL`.
- Many constants (`CSS_ABI_SIZE`, preallocated aux sizes) are heuristic overprovisions that trade memory for latency avoidance.

Study notes:
- Read in this order: queue/format model, hardware startup, pipeline init, then streaming/buffer/parameter flow.
- The firmware interface is explicit: host writes ABI structs into DMA memory, then enqueues DMA addresses through SP queues.

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css.h`
Purpose: primary public interface and core data structures for the CSS subsystem.

Important symbols/configuration:
- Queue IDs: `IPU3_CSS_QUEUE_IN`, `..._OUT`, `..._VF`, `..._STAT_3A`, plus params queue constant.
- Rect IDs: effective, BDS, envelope, GDC.
- `enum imgu_css_pipe_id` distinguishes preview/copy/video/capture/etc.
- `struct imgu_css_buffer` is the host-side buffer tracking object.
- `struct imgu_css_format`, `struct imgu_css_queue`, and `struct imgu_css_pipe` capture format state, queued buffers, binary-specific allocations, aux frames, and parameter pools.
- `struct imgu_css` owns device/MMIO/firmware handles, binaries, pipe array, and enabled-pipe bitmap.
- Inline helpers `imgu_css_buf_state()` and `imgu_css_buf_init()`.

Dependencies:
- Pulls in V4L2 types, ABI types from `ipu3-abi.h`, and pool definitions from `ipu3-css-pool.h`.

Integration role:
- Shared contract for nearly all other files in this subset; `ipu3-css.c` fills/manipulates these structures, parameter code reads them, and DMA/pool layers allocate memory for them.

Risks:
- `IPU3_CSS_QUEUES` includes a params queue slot, but much of the runtime logic handles only a subset of queues explicitly; readers need to track which queue arrays are firmware-facing vs host bookkeeping.
- Many arrays are dimensioned by ABI constants; mismatches with firmware expectations would be catastrophic.

Study notes:
- `struct imgu_css_pipe` is the best summary of per-pipeline state ownership in this driver.

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-dmamap.c`
Purpose: allocates CPU-visible buffers, maps them into the IPU3 IOVA space through the driver MMU, and manages SG mappings.

Important symbols/configuration:
- `imgu_dmamap_alloc_buffer()` allocates zeroed page arrays, preferring higher-order allocations when possible.
- `imgu_dmamap_alloc()` allocates IOVA space, allocates backing pages, MMU-maps them page by page, then `vmap`s them for CPU access and fills `struct imgu_css_map`.
- `imgu_dmamap_free()` unmaps IOVA, `vunmap`s CPU VA, and frees backing pages.
- `imgu_dmamap_map_sg()` maps an external scatterlist into an IOVA range without creating a CPU VA mapping.
- `imgu_dmamap_init()`/`exit()` set up the Linux `iova_domain`.

Dependencies:
- Uses Linux IOVA APIs plus the IPU3 MMU wrapper in `ipu3-mmu.h`.
- Stores results in `struct imgu_css_map` from `ipu3-css-pool.h`.

Integration role:
- Common allocation/mapping substrate for firmware binaries, parameter blocks, ABI buffers, aux frames, and pooled runtime params.

Risks:
- `imgu_dmamap_alloc()` maps pages incrementally; failures require careful rollback and do free/unmap, but any future edits here must preserve that ordering.
- Uses `vmap(..., VM_USERMAP, PAGE_KERNEL)` for kernel access; cacheability and performance choices are hardware-sensitive.
- `imgu_dmamap_map_sg()` assumes page alignment except possibly the final segment length.

Study notes:
- This is not generic DMA API usage; it builds a private IOVA space backed by the IPU3 MMU.

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-dmamap.h`
Purpose: declarations for the CSS/IMGU DMA mapping helper layer.

Important symbols/configuration:
- Declares allocation/free, SG map/unmap, and subsystem init/exit entry points.

Dependencies:
- Depends on `struct imgu_device`, `struct scatterlist`, and `struct imgu_css_map` being visible to includers.

Integration role:
- Consumed by CSS runtime and pool management to abstract device-visible memory creation.

Risks:
- Minimal wrapper header; no obvious local issues beyond include-order dependence for `struct imgu_css_map`.

Study notes:
- Pair this header with `ipu3-css-pool.h` and `ipu3-mmu.h` to understand the memory stack.

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-mmu.c`
Purpose: implements the IPU3 private MMU: two-level page tables, TLB invalidation, CIO gate halt control, and mapping/unmapping APIs used by the DMA map layer.

Important symbols/configuration:
- Addressing geometry is defined by `IPU3_PT_BITS`, `IPU3_L1PT_SHIFT`, `IPU3_L2PT_SHIFT`, and `IPU3_MMU_ADDRESS_BITS`.
- `struct imgu_mmu` owns the MMU register base, spinlock, dummy page/L2PT, allocated L2PT array, L1PT, and exported geometry.
- `imgu_mmu_alloc_page_table()` creates UC page tables prefilled with a dummy PTE.
- `imgu_mmu_get_l2pt()` lazily allocates L2 tables and installs their PTEs in the L1 table.
- `imgu_mmu_map()` / `imgu_mmu_map_sg()` insert mappings; `imgu_mmu_unmap()` removes them.
- `imgu_mmu_init()` wires up dummy entries, programs `REG_L1_PHYS`, invalidates TLB, and opens external memory access; suspend/resume reprogram the L1 root and halt state.

Dependencies:
- Uses runtime PM, polling helpers, page-table memory attributes (`set_memory_uc/wb`), and hardware MMIO registers defined locally.
- Exported via `struct imgu_mmu_info` in the header and consumed by `ipu3-dmamap.c`.

Integration role:
- Lowest-level memory translation layer for the whole CSS path. All DMA/IOVA allocations in this subset ultimately depend on this code being correct.

Risks:
- Hardware has no valid bit, so invalid mappings rely on a dummy page/table design; bugs can turn faults into silent reads/writes to dummy memory.
- Page-table updates are protected by a spinlock, but freeing L2 page tables is never attempted; tables only grow for driver lifetime.
- Unmap stops when it sees a dummy entry, which matches iommu semantics but assumes mappings are contiguous and present.
- Power-state-sensitive TLB invalidation is conditional through `pm_runtime_get_if_in_use()`, so callers must ensure the MMU is resumed when needed.

Study notes:
- Focus on the dummy-page strategy first; it explains most of the implementation choices.

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-mmu.h`
Purpose: public MMU geometry and mapping API for the IPU3 driver.

Important symbols/configuration:
- Defines page size via `IPU3_PAGE_SHIFT` / `IPU3_PAGE_SIZE`.
- `struct imgu_mmu_info` exposes only aperture bounds, hiding private page-table internals.
- Declares init/exit/suspend/resume and map/unmap helpers.

Dependencies:
- Uses `dma_addr_t`, `phys_addr_t`, and scatterlist/device forward declarations.

Integration role:
- Consumed by the DMA mapping layer as the MMU abstraction boundary.

Risks:
- API is thin and low-level; callers are responsible for alignment and size correctness.

Study notes:
- This header intentionally exposes geometry plus verbs, not implementation details; the real behavior is in `ipu3-mmu.c`.
