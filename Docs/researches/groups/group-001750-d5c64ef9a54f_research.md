## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/gsp.c`
- Purpose: main r535 GSP-RM integration layer for Nouveau. It boots firmware, builds shared queues/args, registers RPC/event handlers, translates RM metadata into nvkm state, and handles suspend/resume plus teardown.
- Important symbols: `r535_gsp_intr`, `r535_gsp_msgq_work`, `r535_gsp_get_static_info`, `r535_gsp_rpc_set_registry`, `r535_gsp_set_system_info`, `r535_gsp_msg_run_cpu_sequencer`, `r535_gsp_libos_init`, `nvkm_gsp_radix3_sg`, `r535_gsp_oneinit`, `r535_gsp_init`, `r535_gsp_fini`, exported API table `r535_gsp`.
- Dependencies: heavy coupling to `nvkm_gsp` core helpers, Falcon/MMIO ops, ACPI, DMA/SG APIs, debugfs, RM ABI structs from `nvrm/*.h`, and RPC/event numbers from `rpcfn.h`/`msgfn.h`.
- Integration role: this is the per-generation policy layer behind `rm->api->gsp`; other r535 modules plug into the hooks it installs here. It also seeds internal RM handles (`hInternalClient/Device/Subdevice`) used by later display/FIFO/GR controls.
- Risks: many hard-coded buffer sizes, register offsets, opcodes, and RM assumptions; queue/ring handling and continuation RPCs are easy ABI break points; registry parsing accepts mixed numeric/string values from a module param; debugfs retention path has significant lifetime complexity.
- Study notes: follow the init path in order `oneinit -> libos/rmargs/system_info/registry -> init -> postinit`; suspend path combines FBSR metadata, radix3 construction, RM unload RPC, and delayed resume cleanup; engine index translation here is the bridge from RM interrupt tables to nvkm subdev routing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvdec.c`
- Purpose: r535 NVDEC engine allocator wrapper.
- Important symbols: `r535_nvdec_alloc`, `r535_nvdec`.
- Dependencies: `nvkm_gsp_rm_alloc_get/wr` and ABI struct `NV_BSP_ALLOCATION_PARAMETERS` from `nvrm/nvdec.h`.
- Integration role: fills the `rm->api->nvdec->alloc` hook so FIFO/channel code can instantiate RM NVDEC objects with the selected engine instance.
- Risks: assumes the ABI struct layout and `engineInstance` semantics match RM; no extra validation beyond allocator failure.
- Study notes: pattern matches `nvenc.c`, `nvjpg.c`, `ofa.c`; only the parameter struct type differs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvenc.c`
- Purpose: r535 NVENC engine allocator wrapper.
- Important symbols: `r535_nvenc_alloc`, `r535_nvenc`.
- Dependencies: RM alloc helpers plus `NV_MSENC_ALLOCATION_PARAMETERS`.
- Integration role: installs the NVENC-specific `.alloc` hook in the r535 API table.
- Risks: ABI sensitivity around `engineInstance` and `size`; `prohibitMultipleInstances` is left at zero/default.
- Study notes: function is deliberately minimal; instance selection is the only generation-specific payload it sets.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvjpg.c`
- Purpose: r535 NVJPG engine allocator wrapper.
- Important symbols: `r535_nvjpg_alloc`, `r535_nvjpg`.
- Dependencies: RM alloc helpers plus `NV_NVJPG_ALLOCATION_PARAMETERS`.
- Integration role: provides RM-side object construction for NVJPG engines.
- Risks: same thin-ABI-wrapper concerns as NVDEC/NVENC; no policy beyond `size` and `engineInstance`.
- Study notes: useful as a template for additional engine allocators.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/alloc.h`
- Purpose: defines RM RPC payloads for generic alloc/free operations.
- Important symbols: `rpc_gsp_rm_alloc_v03_00`, `NVOS00_PARAMETERS_v03_00`, `rpc_free_v03_00`.
- Dependencies: only `nvrm/nvtypes.h`; this is a pure ABI header.
- Integration role: shared wire format for `nvkm_gsp_rm_alloc_*` and free flows used throughout r535/r570 modules.
- Risks: flexible array `params[]` and versioned suffixes mean alignment and packing must stay exact.
- Study notes: `hClient/hParent/hObject/hClass/paramsSize` is the common allocation envelope around all engine-specific parameter structs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/bar.h`
- Purpose: RM ABI for BAR PDE updates.
- Important symbols: `NV_RPC_UPDATE_PDE_BAR_TYPE`, `UpdateBarPde_v15_00`, `rpc_update_bar_pde_v15_00`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: consumed by BAR/page-table management code outside this prompt; r535 `gsp.c` stores RM BAR PDE bases that likely pair with this RPC.
- Risks: enum values are protocol-visible; the 64-bit aligned fields must match firmware expectations.
- Study notes: narrow header, but binary-tooling relevant because BAR1/BAR2 PDE sync is central to GSP-managed VM.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ce.h`
- Purpose: ABI for copy-engine object allocation parameters.
- Important symbols: `NVC0B5_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: payload definition for CE allocation code not shown here.
- Risks: only two fields, so misuse is easy if caller assumes defaults that RM no longer accepts.
- Study notes: `engineType` likely maps to RM/NV2080 engine enums from `engine.h`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/client.h`
- Purpose: RM root-client allocation ABI.
- Important symbols: `NV01_ROOT`, `NV0000_ALLOC_PARAMETERS`, `NV_PROC_NAME_MAX_LENGTH`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used directly by r570 client construction and likely by r535 client code outside this prompt.
- Risks: comment says `hClient` must remain first member, so layout is compatibility-critical.
- Study notes: process name support exists in the ABI, but visible constructors only set `processID`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ctrl.h`
- Purpose: generic RM control RPC envelope.
- Important symbols: `rpc_gsp_rm_control_v03_00`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: wraps every control command built via `nvkm_gsp_rm_ctrl_get/push/rd/wr`.
- Risks: flexible-array ABI and command-number coupling; any struct-size mismatch propagates into all control paths.
- Study notes: conceptually parallel to `alloc.h`, but for control commands keyed by `cmd`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/device.h`
- Purpose: RM device/subdevice allocation ABI and class IDs.
- Important symbols: `NV01_DEVICE_0`, `NV0080_ALLOC_PARAMETERS`, `NV20_SUBDEVICE_0`, `NV2080_ALLOC_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: backing structs for creating RM device/subdevice objects, including the internal handles seeded in `r535_gsp_get_static_info`.
- Risks: 64-bit VA fields and flags are ABI-visible; wrong alignment would corrupt later control calls on the object.
- Study notes: this is the base object hierarchy: client -> device -> subdevice.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/disp.h`
- Purpose: large display-control ABI header for GSP/RM.
- Important symbols: internal display write/static-info controls, DP caps/config structs, connector/or/head queries, backlight/HDMI/EDID/AUX/channel pushbuffer structs, many bitfield macros.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: consumed heavily by `r570/disp.c`; also supports r535 ACPI/system-info and display channel plumbing.
- Risks: duplicate macro names appear in the excerpt; bitfield macros are protocol-defining and fragile; many fixed-size buffers and packed control payloads.
- Study notes: split mentally into object classes: internal display controls, DP link controls, DFP/connector queries, and display DMA/PIO channel allocation ABI.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/engine.h`
- Purpose: canonical engine index/type constants bridging MC, RM, and NV2080 naming schemes.
- Important symbols: `MC_ENGINE_IDX_*`, `RM_ENGINE_TYPE`, `NV2080_ENGINE_TYPE_*`, helper macros like `NV2080_ENGINE_TYPE_NVDEC(i)`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used directly by `r535_gsp_xlat_mc_engine_idx`, `r570_fifo_xlat_rm_engine_type`, and engine/channel allocation paths.
- Risks: enum order and numeric values are part of the ABI; visible r570 code references types beyond this r535 excerpt, so cross-generation header drift matters.
- Study notes: this header is the key lookup table for translating interrupt tables and per-engine RM metadata into nvkm engine instances.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/event.h`
- Purpose: RM event object and event-notification ABI.
- Important symbols: `NV01_EVENT_KERNEL_CALLBACK_EX`, `NV0005_ALLOC_PARAMETERS`, `NV2080_CTRL_CMD_EVENT_SET_NOTIFICATION`, `rpc_post_event_v17_00`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: `r535_gsp_msg_post_event` decodes `rpc_post_event_v17_00` and dispatches into per-client event lists.
- Risks: flexible `eventData[]` payload and size checks are safety-critical; handle matching must stay consistent with the client/event object tree.
- Study notes: ties asynchronous RM-originated events back into host-side `idr`-managed clients.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/fbsr.h`
- Purpose: ABI for framebuffer suspend/resume (FBSR) memory allocation and region transfer.
- Important symbols: `rpc_alloc_memory_v13_01`, `pte_desc`, `NV2080_CTRL_INTERNAL_FBSR_INIT_PARAMS`, `...SEND_REGION_INFO_PARAMS`, many `NVOS02_FLAGS_*`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: consumed by r535/r570 FBSR code to describe system-memory mirrors and per-region transfer state during suspend.
- Risks: bitfields in `pte_desc` and `NVOS02_FLAGS_*` are highly layout-sensitive; flexible PTE/PDE arrays can be mis-sized easily.
- Study notes: complements `gsp.c` suspend metadata flow; this header describes the actual memory objects/regions, not just SR meta blobs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/fifo.h`
- Purpose: FIFO/channel/falcon/RC ABI header.
- Important symbols: device-info table structs, `ENGINE_INFO_TYPE`, CE fault size control, constructed falcon info, `NV_CHANNEL_ALLOC_PARAMS`, channel flag/internal-flag macros, bind/schedule controls, promote-ctx control, `rpc_rc_triggered_v17_02`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: central to `r570/fifo.c`, GR context promotion, and RC-triggered event handling; also imported by `gr.h`.
- Risks: very large surface area with many protocol-visible flags and fixed array sizes; comments warn enum ordering is guest/host compatibility-sensitive.
- Study notes: `NV_CHANNEL_ALLOC_PARAMS` is the most important structure for channel bring-up; `ENGINE_INFO_TYPE` explains how RM encodes engine tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/gr.h`
- Purpose: GR-specific control ABI for context-buffer info and buffer IDs.
- Important symbols: `NV2080_CTRL_CMD_INTERNAL_STATIC_KGR_GET_CONTEXT_BUFFERS_INFO`, `NV2080_CTRL_INTERNAL_ENGINE_CONTEXT_BUFFER_INFO`, `NV2080_CTRL_GPU_PROMOTE_CTX_BUFFER_ID_*`.
- Dependencies: `nvrm/nvtypes.h`, then `fifo.h`.
- Integration role: used by `r570/gr.c` to fetch context-buffer sizing and zcull-related context storage.
- Risks: engine-context array indexes must match RM-defined engine IDs exactly.
- Study notes: this header is mostly metadata, not behavior; it tells host code how much memory to allocate/promote for GR state.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/gsp.h`
- Purpose: master r535 GSP-RM ABI header covering static info, system info, registry tables, ACPI data, queue formats, suspend metadata, libos args, sequencer commands, WPR metadata, interrupt tables, and RPC message wire structs.
- Important symbols: `GspStaticConfigInfo`, `GspSystemInfo`, `PACKED_REGISTRY_TABLE`, `GspFwWprMeta`, `msgqTxHeader/msgqRxHeader`, `GSP_ARGUMENTS_CACHED`, `LibosMemoryRegionInitArgument`, `GspFwSRMeta`, `RM_RISCV_UCODE_DESC`, `NV2080_CTRL_INTERNAL_INTR_GET_KERNEL_TABLE_PARAMS`, `rpc_message_header_v03_00`, `GSP_MSG_QUEUE_ELEMENT`.
- Dependencies: `nvrm/nvtypes.h`, `engine.h`, `rpc_generic_union` from elsewhere.
- Integration role: nearly every major path in `gsp.c` and `rpc.c` depends on these structs; this is the ABI contract with GSP firmware/RM for boot, RPC transport, queues, suspend, and discovery.
- Risks: this is the highest ABI-risk header in the set; any misalignment, version mismatch, or field drift breaks boot or RPC transport. It also mixes many concerns, making accidental misuse easier.
- Study notes: treat it as the protocol spec for the whole subsystem. Queue layout, registry packing, sequencer opcodes, and WPR/SR metadata are the most operationally important pieces.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/msgfn.h`
- Purpose: numeric IDs for asynchronous GSP event messages.
- Important symbols: `NV_VGPU_MSG_EVENT_*` enum values, including `GSP_INIT_DONE`, `POST_EVENT`, `RC_TRIGGERED`, `UCODE_LIBOS_PRINT`, `GSP_SEND_USER_SHARED_DATA`.
- Dependencies: none beyond macro scaffolding in the header itself.
- Integration role: `gsp.c` registers handlers against these IDs; `rpc.c` uses them when dispatching unsolicited notifications.
- Risks: IDs are wire protocol constants; silent mismatch would misroute or drop events.
- Study notes: event-space starts at `0x1000`, separate from RPC function numbers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvdec.h`
- Purpose: NVDEC allocation payload ABI.
- Important symbols: `NV_BSP_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: directly written by `r535_nvdec_alloc`.
- Risks: fixed field order; `engineInstance` selects hardware instance and must align with RM engine numbering.
- Study notes: `prohibitMultipleInstances` exists but visible code leaves it unset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvenc.h`
- Purpose: NVENC allocation payload ABI.
- Important symbols: `NV_MSENC_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: directly written by `r535_nvenc_alloc`.
- Risks: same thin ABI concerns as NVDEC.
- Study notes: comment still mentions MSENC, reflecting older naming.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvjpg.h`
- Purpose: NVJPG allocation payload ABI.
- Important symbols: `NV_NVJPG_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: directly written by `r535_nvjpg_alloc`.
- Risks: instance numbering must stay aligned with `engine.h`.
- Study notes: same schema style as NVDEC/NVENC/OFA.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/ofa.h`
- Purpose: OFA allocation payload ABI.
- Important symbols: `NV_OFA_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used by `r535_ofa_alloc`.
- Risks: no instance field in this revision, so multi-instance generations need a newer ABI or external selection mechanism.
- Study notes: simpler than NVDEC/NVENC/NVJPG because only `size` and `prohibitMultipleInstances` are exposed.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/rpcfn.h`
- Purpose: numeric IDs for synchronous RPC function calls between host and GSP-RM.
- Important symbols: `NV_VGPU_MSG_FUNCTION_*` enum, including alloc/control/system-info/registry/continuation and many CTRL helper IDs.
- Dependencies: none beyond header macro scaffolding.
- Integration role: `gsp.c` and `rpc.c` use these IDs to construct and split RPCs; alloc/control helpers rely on them indirectly.
- Risks: large, protocol-visible enum space with deprecated holes and shared RM/UVM IDs; continuation record handling in `rpc.c` depends on exact constant values.
- Study notes: function `70+` range is especially relevant here (`UPDATE_BAR_PDE`, `GSP_SET_SYSTEM_INFO`, `SET_REGISTRY`, `GSP_RM_CONTROL`, `GSP_RM_ALLOC`).

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/vmm.h`
- Purpose: VASpace and page-directory control ABI.
- Important symbols: `FERMI_VASPACE_A`, `NV_VASPACE_ALLOCATION_PARAMETERS`, split-VAS constants, `NV90F1_CTRL_VASPACE_COPY_SERVER_RESERVED_PDES_PARAMS`, `NV0080_CTRL_DMA_SET/UNSET_PAGE_DIRECTORY_PARAMS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: consumed directly by `vmm.c` when creating RM-backed virtual address spaces and syncing reserved PDEs or external page directories.
- Risks: page-table level descriptions and split-VAS constants are correctness-critical; wrong `pageShift` or `physAddress` values could desynchronize host and RM VM views.
- Study notes: this is the bridge between nvkm VMM objects and RM’s own VASpace bookkeeping.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/ofa.c`
- Purpose: r535 OFA engine allocator wrapper.
- Important symbols: `r535_ofa_alloc`, `r535_ofa`.
- Dependencies: RM alloc helpers and `NV_OFA_ALLOCATION_PARAMETERS`.
- Integration role: fills `rm->api->ofa->alloc`.
- Risks: minimal validation; ABI drift in the OFA struct would surface late.
- Study notes: unlike NVDEC/NVENC/NVJPG, there is no instance field to fill.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/rm.c`
- Purpose: assembles the r535 RM implementation tables.
- Important symbols: `r535_wpr_libos2`, `r535_wpr_libos3`, `r535_api`, `r535_rm_tu102`, `r535_rm_ga102`.
- Dependencies: `rm/rm.h`, `nvrm/gsp.h`, and all per-submodule API tables referenced in `r535_api`.
- Integration role: central registration point mapping chipset families to WPR sizing policy and the correct per-generation API vtables.
- Risks: static composition means missing function tables fail only at runtime integration; libos2/libos3 WPR constants are generation-sensitive boot parameters.
- Study notes: TU102 uses `libos2` heap sizing; GA102 switches to `libos3` and a larger minimum heap override.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/rpc.c`
- Purpose: implements r535 GSP RPC/message-queue transport, including message framing, continuation splitting/reassembly, notification dispatch, and reply handling.
- Important symbols: `r535_gsp_msgq_wait`, `r535_gsp_msgq_recv`, `r535_gsp_cmdq_push`, `r535_gsp_msg_recv`, `r535_gsp_rpc_get`, `r535_gsp_rpc_push`, `r535_rpc_status_to_errno`, exported table `r535_rpc`.
- Dependencies: `rm/rpc.h`, `nvrm/rpcfn.h`, shared queue state initialized by `gsp.c`, Falcon kick register `0xc00`.
- Integration role: this is the transport beneath all higher-level alloc/control/RPC helpers. `gsp.c` boot/init logic depends on it for every command and notification.
- Risks: transport code is subtle. Queue wrap handling, size accounting, and split-message continuation logic are all failure-prone; RPC status mapping is intentionally lossy and currently collapses most unknown errors to `-EINVAL`.
- Study notes: the code distinguishes GSP message element headers from embedded RPC headers; large RPC payloads are chunked into `CONTINUATION_RECORD` messages and reassembled on receive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/vmm.c`
- Purpose: wires nvkm VMM/MMU objects to RM/GSP-managed VASpaces.
- Important symbols: `r535_mmu_vaspace_new`, `r535_mmu_vaspace_del`, `r535_mmu_promote_vmm`, `r535_mmu_new`.
- Dependencies: nvkm MMU/VMM internals, `nvrm/vmm.h`, RM alloc/control helpers, `SPLIT_VAS_SERVER_RM_MANAGED_VA_*` constants.
- Integration role: allocates RM VASpace objects, mirrors server-reserved PDEs for non-external VM, or binds an external page directory for promoted VM spaces.
- Risks: assumes a 512 MiB reserved range at exactly 4 GiB and walks nvkm page-table descriptors manually; mismatch between host page-table topology and RM expectations would be severe.
- Study notes: there are two modes: internal RM-managed VASpace with copied reserved PDEs, and external VASpace where RM consumes host page-directory state directly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/Kbuild`
- Purpose: build manifest for the r570 GSP/RM subset.
- Important symbols: object list for `rm.o`, `gsp.o`, `client.o`, `fbsr.o`, `disp.o`, `fifo.o`, `gr.o`, `ofa.o`.
- Dependencies: Kbuild only.
- Integration role: declares which r570 modules are compiled into `nvkm-y`; shows r570 is a separate generation layer alongside r535.
- Risks: visible list omits some possible peers (for example NVDEC/NVENC/NVJPG), so either they are inherited elsewhere or not present in this subset.
- Study notes: useful as a quick map of the implemented r570 surface in the prompt.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/client.c`
- Purpose: r570 RM root-client constructor.
- Important symbols: `r570_gsp_client_ctor`, `r570_client`.
- Dependencies: `rm/rm.h`, `nvrm/client.h`, RM alloc helpers.
- Integration role: supplies the `.client` API hook for r570 object-tree construction.
- Risks: only sets `processID = ~0`; `processName` and other identification remain unset.
- Study notes: the constructor uses the client object both as parent and output object, reflecting root allocation semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/disp.c`
- Purpose: r570 display RM backend for channel allocation, pushbuffer binding, DP capability/control, backlight, and connector/head queries.
- Important symbols: `r570_dmac_alloc`, `r570_disp_chan_set_pushbuf`, `r570_dp_set_indexed_link_rates`, `r570_dp_get_caps`, `r570_bl_ctrl`, `r570_disp_get_active`, `r570_disp_get_connect_state`, `r570_disp_get_supported`, `r570_disp_get_static_info`, table `r570_disp`.
- Dependencies: RM control/alloc helpers, display ABI from `nvrm/disp.h`, `nvhw/drf.h`, internal RM subdevice handles from `gsp->internal`.
- Integration role: concrete display API for r570, bridging nvkm display objects and RM/GSP control RPCs.
- Risks: several control structs appear to rely on fields/macros not visible in the r535 `disp.h` excerpt, which highlights cross-generation ABI/header drift risk; display IDs are treated as bit positions (`BIT(outp->index)` / `BIT(display_id)`), so wrong index interpretation would be user-visible.
- Study notes: split between object allocation (`dmac_alloc`), pushbuffer memory attachment (`set_pushbuf`), and pure control queries. Internal-subdevice controls are used for privileged/static operations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/fbsr.c`
- Purpose: r570 suspend/resume implementation for framebuffer state and BAR2-backed instance memory.
- Important symbols: `r570_fbsr_suspend_channels`, `r570_fbsr_resume`, `r570_fbsr_init`, `r570_fbsr_suspend`, table `r570_fbsr`.
- Dependencies: instmem/bar/gsp/mmu internals, `nvrm/fbsr.h`, `nvrm/fifo.h`, and shared r535 helpers like `r535_fbsr_resume` and `r535_fbsr_memlist`.
- Integration role: extends the generic r535 suspend pipeline with generation-specific channel scheduling control and explicit BAR2 save/restore sequencing.
- Risks: suspend ordering is delicate: channels must stop, instance memory must be saved, BAR2 must be disabled, RM FBSR must be initialized, then resume must reverse that exactly.
- Study notes: this code makes r570 more BAR/instmem aware than the generic r535 GSP core; it preserves both boot and regular instance objects.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/fifo.c`
- Purpose: r570 FIFO/channel backend, including RM channel allocation, RC event handling, constructed-falcon context sizing, and RM-engine translation.
- Important symbols: `r570_chan_alloc`, `r570_fifo_rc_triggered`, `r570_fifo_ectx_size`, `r570_fifo_xlat_rm_engine_type`, table `r570_fifo`.
- Dependencies: FIFO/MMU/runlist internals, `nvrm/fifo.h`, `nvrm/engine.h`, `nvhw/drf.h`, shared `r535_fifo_rc_chid`.
- Integration role: fills the `.fifo` API for r570 and is central to channel creation and per-engine RM metadata interpretation.
- Risks: many packed flag fields and address-space codes are written manually; engine translation table references engine enum values beyond the visible r535 header, so generation/header mismatch is a major maintenance hazard.
- Study notes: `CHID_PER_USERD` and the derived USERD index/page fields encode RM’s channel-to-USERD packing policy; `ectx_size` walks RM-constructed falcon info to size per-engine context buffers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/gr.c`
- Purpose: r570 GR backend for TPC/GPC discovery, scrubber-channel lifecycle, and GR context/zcull metadata fetch.
- Important symbols: `r570_gr_tpc_mask`, `r570_gr_gpc_mask`, `r570_gr_scrubber_ctrl`, `r570_gr_scrubber_init`, `r570_gr_scrubber_fini`, `r570_gr_get_ctxbufs_and_zcull_info`, table `r570_gr`.
- Dependencies: GR/FIFO/MMU internals, `nvrm/gr.h`, `nvrm/engine.h`, RM control/alloc helpers, shared r535 GR helpers like `r535_gr_promote_ctx` and `r535_gr_get_ctxbuf_info`.
- Integration role: implements the r570 `.gr` API and adds the special scrubber-channel setup path for selected TU10x chipsets.
- Risks: scrubber bring-up spans chid allocation, inst memory, VMM creation, RM channel/object allocation, context promotion, and a private RM workaround control; partial-failure cleanup must stay correct.
- Study notes: the scrubber path is chipset-gated and not universal. The context-buffer query path combines static per-engine buffer sizes with separate zcull geometry info, then marks `has_zcull_info` for later consumers.
