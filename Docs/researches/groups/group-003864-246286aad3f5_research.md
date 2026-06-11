## `sources/bpf-next/include/uapi/drm/pvr_drm.h`
- Purpose: PowerVR DRM UAPI header defining the userspace ABI for device queries, BO lifecycle, VM/context management, free lists, HWRT datasets, and job submission.
- Important symbols/configuration: `struct drm_pvr_obj_array` and `DRM_PVR_OBJ_ARRAY()` establish versioned indirect-array passing; `PVR_IOCTL()` builds ioctl numbers; the top-level ABI rules are unusually strict about type alignment, 64-bit struct padding, zeroed explicit/implicit padding, and unions only at struct tail.
- Core ABI surface: `DRM_IOCTL_PVR_DEV_QUERY` multiplexes typed queries via `enum drm_pvr_dev_query`; resource ioctls cover BOs, VM contexts, execution contexts, free lists, HWRT datasets, and `DRM_IOCTL_PVR_SUBMIT_JOBS`; many structs encode reserved fields that must be zero.
- Dependencies/integration: depends on `drm.h`, `<linux/const.h>`, and fixed-width Linux types; integrates with GEM-style handles, GPU virtual addresses, syncobj/timeline syncobj semantics (`drm_pvr_sync_op`), and driver-reported heap/static-data layouts that userspace must honor for mapping and submission.
- Risks/study notes: ABI fragility is the main theme. Callers must validate flag masks, heap bounds, page alignment, context/job-type compatibility, and zero all padding/unused union space. Good study anchors are the array versioning pattern, `DEV_QUERY` discovery flow, and how `drm_pvr_job` ties sync ops, command streams, and HWRT references together.

## `sources/bpf-next/include/uapi/drm/qaic_accel.h`
- Purpose: Qualcomm AI accelerator DRM UAPI for management transactions, buffer creation/mmap, BO slicing, execution, waits, perf stats, and slice detach.
- Important symbols/configuration: `QAIC_TRANS_*` enumerates transaction message types for `qaic_manage_msg`; semaphore protocol is encoded by `struct qaic_sem` plus `QAIC_SEM_*` and `QAIC_SEM_INSYNCFENCE`/`QAIC_SEM_OUTSYNCFENCE`; ioctl IDs run from `DRM_QAIC_MANAGE` through `DRM_QAIC_DETACH_SLICE_BO`.
- Core ABI surface: variable-length transaction streams are passed out-of-line via `qaic_manage_msg.data`; BO execution is modeled through `qaic_execute`/`qaic_partial_execute_entry`; device buffer channels are identified by `dbc_id`; slicing metadata uses `qaic_attach_slice_hdr` plus an array of `qaic_attach_slice_entry`.
- Dependencies/integration: depends only on `drm.h` here, but assumes common kernel size macros (`SZ_4K`) and DRM ioctl encoding; integrates GEM BO handles with device addresses, doorbells, DMA directions, and device-side queue/channel assignment.
- Risks/study notes: several comments describe “must be 0” padding and field-range restrictions, but there are few explicit masks, so validation is ABI-critical. The manage-message format and slice/execution model are the main study targets because they define the command/control plane more than the simple BO ioctls do.

## `sources/bpf-next/include/uapi/drm/qxl_drm.h`
- Purpose: QXL virtual GPU userspace ABI for GEM allocation/mapping, execbuffer submission, surface allocation, dirty-area updates, parameter queries, and client capability reporting.
- Important symbols/configuration: domain constants `QXL_GEM_DOMAIN_*`; reloc model via `struct drm_qxl_reloc` with `QXL_RELOC_TYPE_BO`/`QXL_RELOC_TYPE_SURF`; command submission uses `drm_qxl_command` arrays inside `drm_qxl_execbuffer`.
- Core ABI surface: minimal structs with direct handles and `__u64` user pointers; `DRM_IOCTL_QXL_EXECBUFFER` submits typed command buffers plus relocation arrays; `DRM_IOCTL_QXL_UPDATE_AREA` looks like the 2D damage/flush hook; `DRM_IOCTL_QXL_ALLOC_SURF` exposes explicit surface allocation separate from generic BOs.
- Dependencies/integration: includes `drm.h` only; integrates with GEM handles, mmap offsets, and command relocation patching into command buffers or destination BOs.
- Risks/study notes: this is a compact but pointer-heavy legacy ABI, so 32/64-bit compatibility and alignment rules in comments matter. The main study path is the alloc/map/execbuffer trio and how relocations link submitted command memory to BO/surface objects.

## `sources/bpf-next/include/uapi/drm/radeon_drm.h`
- Purpose: large legacy + KMS Radeon DRM UAPI spanning classic command processor control, SAREA/shared-state protocols, buffer/texture submission, IRQ/fence-like synchronization, and newer GEM/CS/VM interfaces.
- Important symbols/configuration: early sections define legacy upload/state packet enums (`RADEON_UPLOAD_*`, `RADEON_EMIT_*`, `R200_EMIT_*`, `R300_CMD_*`) and SAREA structures such as `drm_radeon_sarea_t`; later sections define KMS-era ioctls like `DRM_IOCTL_RADEON_GEM_CREATE`, `...CS`, `...INFO`, `...GEM_VA`, `...GEM_USERPTR`.
- Core ABI surface: there are effectively two ABIs in one file. The old path uses typed command buffers, cliprects, and state packets; the newer path uses GEM handles, domains, tiling flags, BO mmap/pread/pwrite, chunked CS submission (`drm_radeon_cs_chunk`, `drm_radeon_cs_reloc`, `drm_radeon_cs`), VA mapping, and info queries.
- Dependencies/integration: depends on `drm.h` and shared DRM types like `drm_clip_rect`/`drm_tex_region`; integrates tightly with userspace drivers/X server through frozen numeric defines and mirrored headers, which comments explicitly warn must stay synchronized.
- Risks/study notes: this is ABI-dense and backward-compatibility constrained. Key risks are mixing legacy and GEM-era semantics, relying on deprecated SAREA state, misusing domain/tiling/VM flags, or assuming `userptr` reliability when the header explicitly warns against that. Study it in layers: legacy CP path, memory-management path, then modern GEM/CS/VM path.

## `sources/bpf-next/include/uapi/drm/rocket_accel.h`
- Purpose: very small NPU/accelerator DRM UAPI for BO creation, CPU/NPU ownership transitions, and multi-job/task submission.
- Important symbols/configuration: only four ioctls are exposed: `CREATE_BO`, `SUBMIT`, `PREP_BO`, `FINI_BO`; `drm_rocket_job` separates task arrays from input/output BO handle arrays and versions them with `task_struct_size`/`job_struct_size`.
- Core ABI surface: `drm_rocket_create_bo` returns both GEM handle and device-visible `dma_address` plus mmap offset; `drm_rocket_prep_bo`/`fini_bo` model explicit CPU cache/synchronization ownership; `drm_rocket_submit` passes an array of `drm_rocket_job`, each with sequential tasks on one core.
- Dependencies/integration: includes `drm.h`; integrates GEM BOs with a private per-fd DMA address space and an NPU scheduler that infers dependencies from BO read/write sets.
- Risks/study notes: the ABI is simple but underspecified compared to mature GPU headers. Watch reserved-zero fields, the 32-bit `regcmd` DMA-address field in `drm_rocket_task`, and struct-size versioning for forward compatibility. The ownership transition ioctls are the most important semantic detail because they imply explicit cache coherency management by userspace.

## `sources/bpf-next/include/uapi/drm/tegra_drm.h`
- Purpose: mixed legacy and newer Tegra DRM UAPI covering GEM objects, syncpoints, host1x channel open/close/map/unmap, relocatable command submission, and explicit syncobj/syncpoint synchronization.
- Important symbols/configuration: legacy ioctls occupy `DRM_TEGRA_GEM_CREATE` through `...GEM_GET_FLAGS`; newer channel-based ioctls start at `DRM_COMMAND_BASE + 0x10`; mapping flags are `DRM_TEGRA_CHANNEL_MAP_READ/WRITE`; submit command types are `DRM_TEGRA_SUBMIT_CMD_GATHER_UPTR`, `...WAIT_SYNCPT`, `...WAIT_SYNCPT_RELATIVE`.
- Core ABI surface: legacy submit path uses `drm_tegra_submit` with arrays of syncpts, cmdbufs, relocs, and wait checks; newer submit path uses `drm_tegra_channel_submit` with mapping IDs, gather opcode streams, syncobj in/out, and a single syncpoint increment description/result.
- Dependencies/integration: depends on `drm.h`; integrates GEM handles with host1x class/channel contexts, syncpoint IDs, fence thresholds, and optional cache-coherency capability bits (`DRM_TEGRA_CHANNEL_CAP_CACHE_COHERENT`).
- Risks/study notes: there are two submission models in one header, so consumers must know which driver path they target. Many fields are opaque IDs rather than direct addresses. Study the transition from context-as-`__u64` legacy channels to newer 32-bit channel/mapping IDs, and note the explicit syncpoint lifecycle ioctls in the new API.

## `sources/bpf-next/include/uapi/drm/v3d_drm.h`
- Purpose: Broadcom V3D userspace ABI for BO management, render/TFU/CSD/CPU job submission, syncobj-based synchronization, parameter discovery, and performance monitoring.
- Important symbols/configuration: ioctl set spans `SUBMIT_CL`, `SUBMIT_TFU`, `SUBMIT_CSD`, `SUBMIT_CPU`, perfmon management, and BO helpers; extension framework is built on `struct drm_v3d_extension` with IDs for multi-sync, indirect CSD, timestamp queries, and performance-query helpers.
- Core ABI surface: `drm_v3d_submit_cl` is the render path with BCL/RCL ranges, BO handle lists, optional perfmon, and extensions; `drm_v3d_submit_tfu` and `drm_v3d_submit_csd` cover blit/compute paths; `drm_v3d_submit_cpu` turns the CPU queue into an explicit query-management engine.
- Dependencies/integration: depends on `drm.h`; integrates GEM BO handles, DRM syncobjs/timeline points (`drm_v3d_sem`), per-queue synchronization (`enum v3d_queue`), and perfmon/query facilities exposed through both dedicated ioctls and submit extensions.
- Risks/study notes: extension-linked lists and mixed submission queues make this ABI flexible but easy to misuse. Reserved/MBZ fields are common. Study the base submit structs first, then the extension mechanism, then perfmon/query extensions, because that is where most recent ABI growth is concentrated.

## `sources/bpf-next/include/uapi/drm/vc4_drm.h`
- Purpose: Broadcom VC4 DRM UAPI for command-list submission, BO/shader BO management, waiting, hang-state capture, tiling/label/madvise helpers, and perf monitoring.
- Important symbols/configuration: ioctl set is compact and centered on `DRM_VC4_SUBMIT_CL`; render-target surface metadata is encoded by `drm_vc4_submit_rcl_surface`; submission flags include `VC4_SUBMIT_CL_USE_CLEAR_COLOR` and fixed tile-order controls.
- Core ABI surface: unlike V3D, command/state data is copied from plain userspace memory (`bin_cl`, `shader_rec`, `uniforms`) instead of preexisting BO-resident command streams; BO references are indirect through `bo_handles`; separate ioctls create ordinary BOs and immutable shader BOs.
- Dependencies/integration: depends on `drm.h`; integrates with syncobj wait/signal handles in submit, returns seqnos for older wait paths, and exposes performance counters plus debug hooks (`GET_HANG_STATE`, `LABEL_BO`, `GEM_MADVISE`).
- Risks/study notes: the file explicitly documents validation-driven design because VC4 lacks an MMU, so command/uniform/shader layout is security-sensitive. Study the submit struct carefully: it embeds render pass setup, BO reference indirection, and sync/perf hooks in one ABI object.

## `sources/bpf-next/include/uapi/drm/vgem_drm.h`
- Purpose: tiny virtual GEM synchronization UAPI exposing only fence attach and fence signal operations.
- Important symbols/configuration: ioctl numbers are `DRM_VGEM_FENCE_ATTACH` and `DRM_VGEM_FENCE_SIGNAL`; attach flags include `VGEM_FENCE_WRITE`; top-level operation flags are `DRM_VGEM_FENCE_ATTACH`/`DRM_VGEM_FENCE_SIGNAL` constants, not many richer capabilities.
- Core ABI surface: `drm_vgem_fence_attach` binds a fence to a GEM handle and returns `out_fence`; `drm_vgem_fence_signal` signals an existing fence by ID.
- Dependencies/integration: includes `drm.h`; integrates with GEM objects and fence IDs as a minimal cross-driver/test utility surface rather than a full rendering ABI.
- Risks/study notes: because the ABI is so small, semantics live almost entirely in naming and caller discipline. The main thing to study is how fence attach/signal can be used as a test or synchronization shim around GEM objects.

## `sources/bpf-next/include/uapi/drm/virtgpu_drm.h`
- Purpose: Virtio GPU DRM UAPI for mapping, command execution, resource creation/info, host transfers, waits, capability queries, blob resources, and context initialization.
- Important symbols/configuration: execution flags include fence-fd import/export and ring selection (`VIRTGPU_EXECBUF_*`); capability params (`VIRTGPU_PARAM_*`) advertise major feature gates like blob resources, host-visible memory, cross-device sharing, and context init; blob memory/flag enums define the modern resource model.
- Core ABI surface: `drm_virtgpu_execbuffer` submits a command blob plus BO handles, optional fence FD, ring index, and syncobj arrays with versioned stride; classic 3D resources use `drm_virtgpu_resource_create` and transfer structs; newer shared resources use `drm_virtgpu_resource_create_blob`; context configuration is extensible through `drm_virtgpu_context_init` and `drm_virtgpu_context_set_param`.
- Dependencies/integration: depends on `drm.h`; integrates GEM-style BO handles with virtio/host resources, multiple capset families (`VIRGL`, `VENUS`, `CROSS_DOMAIN`, etc.), syncobj/timeline-style points, and event delivery (`VIRTGPU_EVENT_FENCE_SIGNALED`).
- Risks/study notes: the ABI is feature-gated and version-sensitive, so callers must query params/capsets instead of assuming support. Blob resource rules are nuanced, especially around host3D vs guest memory and optional creation commands. Study execbuffer first, then resource models, then context-init capability negotiation.

## `sources/bpf-next/include/uapi/drm/vmwgfx_drm.h`
- Purpose: VMware SVGA/vmwgfx UAPI spanning device queries, host contexts/surfaces/shaders, execbuf/fence handling, BO allocation, overlays/streams, CPU sync, present/readback, layout update, guest-backed surfaces, messaging, and guest stats.
- Important symbols/configuration: ioctl namespace is broad, with older aliases intentionally overlaid (`ALLOC_DMABUF`/`ALLOC_BO`, `UNREF_DMABUF`/`HANDLE_CLOSE`); numerous small enums define handle types, shader/context/surface versions, fence flags, CPU-sync ops, and surface flags.
- Core ABI surface: `drm_vmw_execbuf_arg` plus `drm_vmw_fence_rep` form the central submission/synchronization path; surfaces are represented through create/ref unions for both legacy and guest-backed variants; BO allocation returns host-usable identifiers (`cur_gmr_id`, `cur_gmr_offset`) and mmap handles; many ioctls use unions to preserve ABI compatibility between request/response forms.
- Dependencies/integration: depends on `drm.h` and `drm_event`; integrates with the SVGA host command stream model, guest memory regions/MOBs, explicit fences/events, display presentation, and optional overlay/stream and shader subsystems.
- Risks/study notes: this is a large compatibility-heavy ABI with many deprecated-but-retained entry points and host-visible object IDs. Unions, aliased ioctls, and fence error semantics deserve careful study. A practical reading order is: getparam/BO allocation, execbuf/fences, surfaces/context lifecycle, then specialized features like streams, present, synccpu, and stats.
