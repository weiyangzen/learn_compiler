## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/device_access/device_access.h`
Public low-level SRAM/register access contract for the ISP subsystem. Key symbols are `sys_address`/`hrt_address`, global base-address setters/getters, and typed aligned `ia_css_device_load/store_*` entry points plus bulk `load/store`; it depends on `type_support.h` and `system_local.h` for integer/address types. Integration-wise, implementations must add the subsystem base offset transparently; study risk is that alignment, address width, and 64-bit behavior are delegated to unseen implementations.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/dma.h`
Compile-time wrapper for the DMA device-level interface. It pulls in `system_local.h` and `dma_local.h`, defines `STORAGE_CLASS_DMA_H/C`, and selects `dma_public.h` vs `dma_private.h` based on `__INLINE_DMA__`. Its main integration role is API shape control across SP/ISP/host builds; the main risk is that behavior depends heavily on include-path and macro configuration rather than this file itself.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/event_fifo.h`
Same wrapper pattern for the event FIFO/IRQ event bridge. It exposes `STORAGE_CLASS_EVENT_H/C` and switches between `event_fifo_public.h` and `event_fifo_private.h` via `__INLINE_EVENT__`. Study note: actual semantics are not here, so build configuration determines whether users see extern declarations or inline implementations.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/fifo_monitor.h`
Wrapper header for FIFO monitor APIs. Important pieces are `fifo_monitor_local.h`, `STORAGE_CLASS_FIFO_MONITOR_H/C`, and the `__INLINE_FIFO_MONITOR__` split between public and private forms. Integration is purely compile-time dispatch; any register map or state layout lives elsewhere.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/gdc_device.h`
Wrapper for the GDC device API, with the usual `system_local.h`/`gdc_local.h` dependency and `__INLINE_GDC__`-controlled inclusion of `gdc_public.h` or `gdc_private.h`. Its visible purpose is namespace separation because `gdc.h` already exists. Risk is low here, but consumers must know which build mode provides inline definitions.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/gp_device.h`
Compile-time DLI wrapper for a generic-purpose device block. It defines `STORAGE_CLASS_GP_DEVICE_H/C` and selects `gp_device_public.h` or `gp_device_private.h` through `__INLINE_GP_DEVICE__`. Only integration scaffolding is visible; all register/state meaning is external.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/gp_timer.h`
Wrapper for GP timer access, explicitly tying `system_local.h` to base-address definitions and `gp_timer_local.h` to register offsets. It exports `STORAGE_CLASS_GP_TIMER_H/C` and public/private selection via `__INLINE_GP_TIMER__`. Study risk is that timer ID semantics and register programming are not visible here.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/hmem.h`
Wrapper for HMEM device access. It follows the same DLI pattern with `hmem_local.h`, `STORAGE_CLASS_HMEM_H/C`, and `__INLINE_HMEM__`. This file’s role is structural rather than behavioral.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/csi_rx_public.h`
Host-visible CSI-RX frontend/backend API with two layers: NCI state inspection (`*_get_state`, `*_dump_state`, lane state) and DLI register load/store (`*_reg_load/store`). It depends on many controller/state/ID types from unseen headers and clearly splits FE vs BE responsibilities. Risks: raw register offsets are exposed directly, lane/state types are opaque here, and comment typos suggest this interface was lightly maintained.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/debug_public.h`
Declares a debug trace queue abstraction backed by duplicated local/remote buffers, with globals `debug_data_ptr`, `debug_buffer_address`, and `debug_buffer_ddr_address`. Core APIs are emptiness check, dequeue, sync variants, and buffer init/mode setters; dependencies include `type_support.h`, `ia_css_types.h`, and `system_local.h`. The main risk is semantic: comments admit local empty state may not reflect remote data, so users need to understand sync timing.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/dma_public.h`
Public host DMA register API: `dma_reg_store/load` plus `dma_set_max_burst_size`. It depends on `system_local.h` for `dma_ID_t`, `dma_connection`, and `hrt_data`, and integrates as the minimal host control surface over a DMA instance. Risks are raw register indexing and device-specific interpretation of burst sizing.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/event_fifo_public.h`
Public token/event queue API with blocking waits, conditional waits, send/receive token, and queue status predicates. It depends on `type_support.h` and `system_local.h`, and conceptually bridges firmware event queues to host/cell code. Main study risk is blocking behavior: callers need implementation details to reason about deadlock, fairness, or wakeup conditions.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/fifo_monitor_public.h`
Defines opaque FIFO monitor/channel/switch state types and exposes state getters, mux selector control, and raw register load/store. Integration role is observability and routing control for a FIFO fabric. Risks are direct use of raw IDs/register indices and the absence of visible validation rules.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/gdc_public.h`
GDC host API centered on LUT programming: `gdc_lut_store`, LUT format conversion for ISP consumption, and `gdc_get_unity`. It relies on `gdc_ID_t` and `HRT_GDC_N` from external headers, and comments document hardware-specific layout/format assumptions. Key risk is ABI/device specificity: callers must not partially update LUTs and must honor hidden hardware encoding rules.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/gp_device_public.h`
Host API for a generic-purpose device block, with opaque `gp_device_state_t`, a state getter, and raw register load/store. Integration is basic control/status access through `gp_device_ID_t`. Note the type asymmetry: store takes `unsigned int reg_addr`, load takes `hrt_address`, which is a small interface inconsistency worth checking in implementations.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/gp_timer_public.h`
Very small timer API: `gp_timer_init` and `gp_timer_read`. It exposes only timer-ID based initialization and 32-bit reads, implying the rest of timer configuration is fixed per platform. Risk is limited visibility into timer mode or rollover behavior.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/hmem_public.h`
Single-purpose API returning `sizeof_hmem(ID)`. The comment clarifies this is address-map footprint, not necessarily logical storage capacity. Integration is lightweight sizing/metadata; risk is misuse if callers assume internal usable bytes.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/input_formatter_public.h`
Public host control for the input formatter: reset, FIFO blocking mode for simulation races, alignment query, switch/state/bin-copy state capture, and raw register load/store. It depends on opaque formatter state types and `system_local.h` IDs. Important study point is the explicit HW-vs-simulation divergence around blocking mode.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/irq_public.h`
Low-level IRQ controller API spanning register access, channel enable/disable, pulse mode, clear-all, active-channel iteration, software IRQ raising, and virtual super-IRQ helpers. It integrates host code with both physical IRQ blocks and a synthesized `virq` layer. Main risks are hidden concurrency/state rules and the “`strtok()`-like” channel iteration contract, which is easy to misuse in handlers.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isp_public.h`
Host-facing ISP cell control surface: IRQ enable, status/control register access with bit helpers, DMEM block access, 32-bit DMEM helpers, a word-concatenation utility, and lifecycle/status calls like `isp_start`/`isp_wake`. It depends on `system_local.h` and `type_support.h`, and is the main raw host entry into ISP execution state. Risks are obvious: direct register/DMEM programming, raw addresses, and implementation-defined meaning of ready/sleep bits.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isys_dma_public.h`
Specialized DMA API for the ISYS 2401 block: register load/store and max-burst control. It is narrower than the generic DMA API and uses `isys2401_dma_ID_t`. Study note: this is hardware-generation-specific surface, so portability is intentionally limited.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isys_irq_public.h`
Public ISYS IRQ-controller API with state get/dump, register access, and status-enable. It depends on `isys_irq_global.h`/`local.h` rather than the generic wrapper pattern. Risk: since the file is thin and always extern-declared, hardware semantics and locking must be understood from the implementation side.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isys_stream2mmio_public.h`
State inspection and register access API for `stream2mmio`, including controller-wide state, per-SID state, raw register load/store, and dump/print helpers. It is split into NCI and DLI like other host headers. Risks are opaque SID/controller types and the reliance on raw register offsets with no visible bounds.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/mmu_public.h`
MMU control API plus inline MMIO helpers. Important functions are page-table base index set/get, cache invalidation, and inline `mmu_reg_store/load`, which assert `ID < N_MMU_ID` and valid `MMU_BASE[ID]`, then call `ia_css_device_store/load_uint32`. Integration-wise this is one of the few files with concrete implementation logic; risk is tight coupling to initialized device-access callbacks and 32-bit MMU register width assumptions.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/pixelgen_public.h`
Host API for pixel generator state dump/load/store. It follows the familiar NCI+DLI split and exposes raw register offsets plus opaque state types. Risk is low in this header itself; actual behavior is fully implementation-defined.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/sp_public.h`
SP cell control and DMEM access API analogous to `isp_public.h`, but with 8/16/32-bit DMEM helpers. It is central to host control over the SP processor and memory window. Risks are raw-address programming and the lack of visible range/alignment guarantees.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/tag_public.h`
Declares tag descriptor creation and 32-bit encoding helpers for continuous capture tagging. It integrates with `struct sh_css_tag_descr` from shared headers and likely feeds firmware-visible metadata. Study note: the actual bit layout lives in `tag_global.h`/`tag.c`, so this is just the public façade.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/timed_ctrl_public.h`
Timed-control API for scheduling writes: direct register store plus generic, SP-targeted, and GPIO-targeted send-command helpers. It depends on multiple subsystem IDs from `system_local.h`. The visible risk is ABI permanence around misspelled `*_commnd` names, which are likely intentionally preserved.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/vamem_public.h`
Empty public header for VAMEM. Its only visible purpose is to reserve/include a public API surface for this device family. Study note: absence of declarations suggests host code either does not need direct VAMEM functions here or they live elsewhere.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/vmem_public.h`
Stub host header that only includes `isp.h` for `tmemvectoru`-related types. It exports no VMEM API of its own, so its integration role is type propagation. Risk is hidden coupling: consumers may pull in far more ISP definitions than expected.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/input_formatter.h`
Compile-time wrapper around input-formatter local/public/private headers. It defines `STORAGE_CLASS_INPUT_FORMATTER_H/C` and switches on `__INLINE_INPUT_FORMATTER__`. This file is pure scaffolding for cross-cell builds.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/input_system.h`
Same wrapper pattern for the input-system API, using `input_system_local.h` and `__INLINE_INPUT_SYSTEM__`. Visible role is include/ABI organization only. Actual input-system functionality is out of scope here.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/irq.h`
Generic IRQ wrapper header selecting extern declarations or inline implementation via `__INLINE_IRQ__`. It depends on `system_local.h` and `irq_local.h`. Integration is straightforward compile-time shaping.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/isp.h`
Wrapper for the ISP-cell API. It uses `isp_local.h`, defines `STORAGE_CLASS_ISP_H/C`, and switches on `__INLINE_ISP__`; the `#else` comment has a typo (`__INLINE_iSP__`), but the preprocessor logic is unaffected. This is another build-time surface-management header.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/isys_irq.h`
Thin umbrella include for ISYS IRQ support. It brings in `type_support.h`, `system_local.h`, and `isys_irq_public.h`, without the public/private split used elsewhere. Study note: ISYS IRQ handling appears structurally separate from the generic DLI wrapper family.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/isys_stream2mmio.h`
Wrapper for `stream2mmio` with `isys_stream2mmio_local.h` and `__INLINE_STREAM2MMIO__` gating public vs private headers. Like similar files, it exists to keep the API uniform across host/SP/ISP builds. No behavior is visible here.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/math_support.h`
Small macro utility header. Key symbols are `CEIL_DIV`, `CEIL_MUL`, `CEIL_SHIFT`, and host-side fallback `OP_std_modadd`; it also deliberately includes `linux/minmax.h` to override kernel `max/min`. Risks are standard macro pitfalls: repeated argument evaluation and assumptions about valid divisors/shifts.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/misc_support.h`
Miscellaneous helpers: `NOT_USED(a)` and `tot_bytes_for_pow2_align(pow2, cur_bytes)`. The alignment macro is efficient but assumes `pow2` really is a power of two. This file is generic support glue.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/mmu_device.h`
MMU-device wrapper that includes `system_local.h`, `mmu_local.h`, and `mmu_public.h` directly because `mmu.h` already exists. Unlike most peers, it does not offer a public/private inline split. Integration note: `mmu_public.h` already contains inline register access, so this file is just a naming bridge.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/pixelgen.h`
Wrapper for pixel generator APIs. It depends on `pixelgen_local.h` and toggles between `pixelgen_public.h` and `pixelgen_private.h` via `__INLINE_PIXELGEN__`. Again, pure API organization.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/platform_support.h`
Platform glue header pulling in Linux delay/kernel/string support, redefining `UINT16_MAX`, `UINT32_MAX`, `UCHAR_MAX`, and providing `CSS_ALIGN(d, a)` via GCC `aligned`. It underpins many ABI-sensitive structs. Risks: limit macro redefinitions can collide with standard headers, and alignment behavior is compiler-specific.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/print_support.h`
Debug-print adapter around a host-supplied `sh_css_printf` callback. `ia_css_print` is a safe inline varargs wrapper, and macros `PRINT`, `PERROR`, `PDEBUG`, `PWARN` build on it. Risk: `PWARN(format, ...)` ignores its `format` parameter and always prints only `"warning: "`, which looks like a real macro bug.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/queue.h`
Queue wrapper shared across cells. It includes `queue_local.h` and, in non-inline mode, pulls `ia_css_queue.h` rather than the commented-out `queue_public.h`; inline mode uses `queue_private.h`. Study note: the public queue surface is intentionally delegated to another header, so tracing queue APIs requires following that indirection.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/resource.h`
Standard DLI wrapper for resource-manager APIs using `resource_local.h` and `__INLINE_RESOURCE__`. Visible behavior is limited to storage-class/public-private selection. Actual resource semantics are elsewhere.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/sp.h`
Wrapper for SP cell APIs. It includes `sp_local.h`, defines `STORAGE_CLASS_SP_H/C`, and chooses `sp_public.h` or `sp_private.h` via `__INLINE_SP__`. Like `isp.h`, it is compile-time plumbing.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/tag.h`
Wrapper for tag APIs. It includes `tag_local.h`, defines storage-class macros, and toggles between `tag_public.h` and `tag_private.h` with `__INLINE_TAG__`. This file itself contains no encoding logic.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/timed_ctrl.h`
Wrapper for timed-control APIs. It uses `timed_ctrl_local.h`, `STORAGE_CLASS_TIMED_CTRL_H/C`, and `__INLINE_TIMED_CTRL__`. Its role is structural and consistent with the rest of the device wrapper family.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/type_support.h`
Core Linux-host type bridge. It defines bit-width constants, `CHAR_BIT`, includes Linux errno/limits/types, and provides `HOST_ADDRESS(x)` as an `unsigned long` cast. Risk: this creates hard Linux coupling and may shadow standard `CHAR_BIT`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/vamem.h`
VAMEM wrapper that includes `system_local.h`, `vamem_local.h`, and the empty `vamem_public.h`. It exposes no additional logic. Study note: this is currently just a placeholder API boundary.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/vmem.h`
VMEM wrapper header with the standard `__INLINE_VMEM__` public/private split and `vmem_local.h` dependency. It exists to centralize VMEM API inclusion per target. Actual VMEM operations are not visible in this subset.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/host/queue_local.h`
Host-local queue header that only includes `queue_global.h`. It suggests queue specialization is either absent or deferred. There is no host-only queue metadata here.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/host/queue_private.h`
Empty private queue header. Its visible role is to satisfy the wrapper/include pattern for inline mode. No implementation is present in this subset.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/host/tag.c`
Implements tag descriptor construction and 32-bit encoding. `sh_css_create_tag_descr` just fills `struct sh_css_tag_descr`; `sh_css_encode_tag_descr` computes sign bits, enforces `exp_id` exclusivity via `assert`, and packs either capture fields or exposure ID using `TAG_*` shifts. Risks: values are silently truncated to 8 bits, and the final packing uses `skip << TAG_OFFSET_SHIFT` and `offset << TAG_SKIP_SHIFT`, which is either a non-obvious convention or a likely field-swap bug worth verifying.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/host/tag_local.h`
Local tag header that imports shared encoding definitions and adds `SH_CSS_MINIMUM_TAG_ID` as `-1`. It is a small host-side extension point. Study note: no other local policy is visible here.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/host/tag_private.h`
Empty private tag header. It exists only to complete the public/private wrapper pattern. No inline helpers are defined.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/queue_global.h`
Empty global queue header. It marks a shared namespace/location but contributes no constants or types in this subset. If queue ABI exists, it is elsewhere.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/sw_event_global.h`
Defines software-event ABI shared across subsystems: `MAX_NR_OF_PAYLOADS_PER_SW_EVENT`, `enum ia_css_psys_sw_event`, and `enum ia_css_isys_sw_event`. These enums encode host↔SP/ISYS protocol events like buffer enqueue/dequeue and stream start/stop. Risk: enum ordering is protocol-visible and should remain stable.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_shared/tag_global.h`
Shared tag ABI: constants for tag kinds and bit positions plus `struct sh_css_tag_descr`. Comments define the semantics of `num_captures`, `skip`, `offset`, and `exp_id`, including the mutual-exclusion rule for `exp_id`. Risk: the layout gives only 8 bits to each packed field, so callers must stay within that range or accept truncation.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_streaming_to_mipi_types_hrt.h`
Defines convenience masks/LSB offsets for packing streaming-to-MIPI words, derived from `streaming_to_mipi_defs.h`. Important macros are `_HIVE_ISP_CH_ID_MASK`, `_HIVE_ISP_FMT_TYPE_MASK`, and the derived field LSBs. Integration is bitfield manipulation; risk lies entirely in correctness of the upstream width macros.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_types.h`
Fundamental HRT type system: boolean/integer typedefs, width constants, `hrt_data` as 32-bit, `hrt_address` as 64-bit, simulation address types, and many ID aliases for MMIO/streaming devices. This file underpins the entire CSS hardware abstraction. Risk is portability: it assumes specific integer widths and makes host/target address-size decisions central to ABI.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hmm/hmm.c`
Top-level host memory manager for ISP virtual memory. Important globals are `bo_device`, `dummy_ptr`, and `hmm_initialized`; key flows are init/cleanup, lazy allocation via `__hmm_alloc`, BO-backed read/write/set paths using `vmap` or `kmap_local_page`, cache flushing, address translation, mmap, and host mapping helpers. Major risks are lazy init races, the special reservation of virtual address `0`, heavy dependence on correct cache flush behavior, and error handling that logs but often recovers by fallback path.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hmm/hmm_bo.c`
Implements the BO allocator and MMU binding layer. Important structures/algorithms are the free/allocated rbtrees, linked-list chaining of equal-sized free BOs, split/merge helpers, page allocation for `HMM_BO_PRIVATE` vs `HMM_BO_VMALLOC`, MMU map/unmap, `vmap`/`vunmap`, `kref` lifetime management, and user `mmap` integration. Risks are high due to allocator complexity: several data structures must stay consistent under locking, release paths auto-clean misuse by warning and continuing, and address/page bookkeeping is mostly `unsigned int`, which constrains assumptions.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css.h`
Aggregator header for the CSS API. It re-exports many public subsystem headers and explicitly asks developers not to add code here. Integration role is a single include point for consumers.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_3a.h`
Defines ISP-format and host-mapped 3A statistics structures plus translation/allocation APIs. Important symbols are `enum ia_css_3a_tables`, `struct ia_css_isp_3a_statistics`, `struct ia_css_isp_3a_statistics_map`, size macros, and the `static_assert` locking struct ABI to computed size. Risks: the ABI is pointer-size-sensitive, direct copies are discouraged by design, and callers must use the translation helpers rather than reinterpret raw ISP buffers.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_acc_types.h`
Large ABI-heavy header describing acceleration modes, cells, firmware blobs, ISP binary capabilities, and accelerator firmware packaging. Key items include `enum ia_css_acc_type`, `struct ia_css_blob_info`, `struct ia_css_binary_info/xinfo`, firmware info unions, and macros for navigating variable-layout accelerator blobs. Risks are substantial: many fields are offset-based, packed/aligned for binary compatibility, comments note refactoring debt and include-path fragility, and even small enum/layout changes would be firmware-visible.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_buffer.h`
Defines the generic buffer container used for queueing between host and ISP/SP. Important pieces are `enum ia_css_buffer_type`, `struct ia_css_buffer` with typed payload union, `driver_cookie`, timing fields, and `ia_css_dequeue_param_buffers()`. Integration role is cross-subsystem buffer transport; risk is that consumers must strictly match `type` to the active union member.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_control.h`
Top-level CSS lifecycle/control API: `ia_css_init/uninit`, optional separate ISYS event queue enablement, SP/ISP status polling, and SP start/stop. It depends on the environment, firmware, and IRQ headers. Main study notes are the explicit init order (`ia_css_load_firmware()` first) and the deprecated transitional ISYS queue toggle.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_device_access.c`
Implements the environment-backed device-access shims. `ia_css_device_access_init` copies an `ia_css_hw_access_env`, the typed load/store functions dispatch through that callback table, and bulk load/store pass sizes as `uint32_t`. Risks: 64-bit load/store are explicitly unimplemented and `assert(0)`, and there is no local guard against use before `my_env` is initialized.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_device_access.h`
Declaration header for the device-access shim implemented above. It exposes 8/16/32/64-bit and bulk access plus init from `ia_css_hw_access_env`. The main study note is the API/implementation mismatch: 64-bit functions are declared as normal even though the visible implementation aborts.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_dvs.h`
DVS/SKC-DVS statistics ABI and helper API. Important items are `struct ia_css_isp_dvs_statistics`, `struct ia_css_isp_dvs_statistics_map`, the host/ISP unions, size `static_assert`, and allocate/translate/get/free entry points for DVS, DVS2, and SKC variants. Risks mirror 3A: callers should not directly consume raw ISP memory without translation/mapping discipline, and the correct union arm must match the selected statistics type.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_env.h`
Defines the host environment callback surfaces used by CSS: CPU memory flush, hardware access, and debug/error printing, all grouped in `struct ia_css_env`. This is the main portability seam between CSS code and the operating environment. Risk is that callback completeness and semantics are entirely caller-supplied, so initialization quality directly affects every hardware access path.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_err.h`
Small header carrying firmware warning codes like queue-full, locked buffers, and frame/parameter mismatch. These warnings are later surfaced in event handling. Study note: enum values are part of the firmware-to-host signaling contract.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_event_public.h`
Defines host-visible CSS event types as bitmasks, the `struct ia_css_event` payload, and PSYS/ISYS dequeue APIs. The comments explicitly warn that event enums must stay synchronized with multiple firmware/internal files, and they explain exposure-ID semantics and ISR safety differences between PSYS and ISYS queues. Risks: event values are not ordinal enums but bit flags, and ABI drift here would break host/SP event translation.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_firmware.h`
Firmware package/load API. It introduces `struct ia_css_fw` and `ia_css_load_firmware()`/`ia_css_unload_firmware()`, with `struct device` and `ia_css_env` dependencies. The key lifecycle risk is that unload is only valid after CSS has been uninitialized.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_frac.h`
Defines fixed-point typedef aliases such as `ia_css_u0_16`, `ia_css_u5_11`, `ia_css_u8_8`, and `ia_css_s0_15`. The comment notes that “16-bit” fixed-point values intentionally occupy 32 bits. This is simple ABI vocabulary rather than logic.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_frame_format.h`
Enumerates supported frame formats across RAW, RGB, YUV, binary, and CSI/MIPI layouts. It also documents a long list of places that assume the exact enum order, and defines `IA_CSS_FRAME_FORMAT_NUM` outside the enum for toolchain reasons. Risk is very high for any reorder/add/remove operation because this enum is duplicated across tables and firmware-side code.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_frame_public.h`
Core frame ABI: plane descriptors, format-specific plane unions, frame info, crop info, frame delay enum, and `struct ia_css_frame` with `vb2_v4l2_buffer` first for videobuf2 embedding. Important integration points are `data`/`data_bytes`, `dynamic_queue_id`, `buf_type`, `exp_id`, and the allocation/free helpers. Risks are ABI and ownership complexity: this struct serves both V4L2 buffer integration and internal CSS use, and union interpretation depends strictly on `frame_info.format`.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_host_data.h`
Opaque host-data allocation API with `ia_css_host_data_allocate/free`. It depends on `ia_css_types.h` but does not expose the struct definition here. Study note: this is intentionally an ownership wrapper, so size/layout must be traced elsewhere.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_input_port.h`
Defines input-port selection and CSI-2 compression settings. Important symbols are backward-compatibility macros mapping legacy CSS API names to `MIPI_PORT*_ID`, `enum ia_css_csi2_compression_type`, `struct ia_css_csi2_compression`, and `struct ia_css_input_port`. Risks are mostly API migration related: the compatibility macros are marked for removal, and compression fields are only meaningful when compression is enabled.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_irq.h`
Public interrupt API spanning interrupt type enums, deprecated hardware-specific IRQ bit definitions, receiver error bits, `struct ia_css_irq`, and helpers for translation, RX error get/clear, and enable/disable. Integration-wise it bridges raw hardware interrupt state to CSS concepts, but several comments explicitly call large parts deprecated/non-portable. Risk: the docs describe richer interrupt translation than the visible `ia_css_irq_translate(unsigned int *info)` signature suggests, so callers should verify actual usage patterns.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_configs.c`
Generated code that writes per-binary ISP kernel configuration blocks into DMEM parameter memory. Each function follows the same pattern: check `binary->info->mem_offsets.offsets.config`, fetch size/offset for a config slice, then call the kernel-specific packer into `binary->mem_params.params[...]`. Study risks: silent no-op when offsets/sizes are zero, strong dependence on generated offset metadata, and limited defensive checking beyond presence/size.

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_isp_configs.h`
Declares configuration IDs, the DMEM offset table layout, and, when `IA_CSS_INCLUDE_CONFIGURATIONS` is defined, includes many kernel-specific host config headers and prototypes for configuration writers. This header is the schema linking binary memory-offset metadata to concrete config packers. Risk: enum/struct ordering is ABI-like, and public surface changes with a preprocessor macro.


