## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/gsp.c`
- Purpose: r570-specific GSP RM glue that fills the `nvkm_rm_api_gsp` vtable for boot/resume, static discovery, system-info RPC, suspend/resume sizing, and MC-engine index translation.
- Important symbols/config: `r570_gsp_get_static_info()` consumes `GspStaticConfigInfo` via `NV_VGPU_MSG_FUNCTION_GET_GSP_STATIC_INFO`; `r570_gsp_set_system_info()` populates `GspSystemInfo`; `r570_gsp_set_rmargs()` fills `GSP_ARGUMENTS_CACHED`; `r570_gsp_xlat_mc_engine_idx()` maps RM MC engine constants to `nvkm_subdev_type`/instance pairs.
- Dependencies: heavy reuse of r535 helpers (`r535_gsp_msg_ntfy_add`, ACPI readers, FB static-info helper) plus r570 GR helpers (`r570_gr_gpc_mask`, `r570_gr_tpc_mask`), PCI helpers, ACPI, and Linux `video_is_primary_device()`.
- Integration role: this is the per-generation policy layer that lets generic GSP bring-up code talk to 570.144 firmware layout and topology conventions.
- Risks: `sr_data_size()` assumes WPR offsets are consistent; `get_static_info()` mutates WPR metadata when `offset_set_by_acr` is true; engine translation covers only a subset of MC indices and silently returns false otherwise.
- Study notes: the GR GPC/TPC enumeration loop is the only place here deriving runtime shader topology; ACPI population is intentionally compiled out unless both ACPI and x86 are enabled.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/client.h`
- Purpose: minimal extracted RM client-allocation ABI for root-client creation.
- Important symbols/config: `NV01_ROOT`, `NV_PROC_NAME_MAX_LENGTH`, and `NV0000_ALLOC_PARAMETERS` with strict field ordering (`hClient` must stay first).
- Dependencies: `nvrm/nvtypes.h` for NVIDIA scalar/handle typedefs and alignment macros.
- Integration role: used when Nouveau marshals RM allocation RPCs using 570-series header-compatible layouts.
- Risks: this is an excerpt, so any firmware/header drift in struct packing or maximum name length would break ABI compatibility.
- Study notes: `pOsPidInfo` is 8-byte aligned `NvP64`, showing these headers care about firmware-visible layout, not just C semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/disp.h`
- Purpose: extracted 570-series display RM ABI: control command IDs, connector/DP/static-info structs, pushbuffer/channel allocation structs, and many bitfield constants.
- Important symbols/config: `NV2080_CTRL_INTERNAL_DISPLAY_GET_STATIC_INFO_PARAMS`, `NV0073_CTRL_*` command IDs, DP capability structs, backlight brightness structs, `NV2080_CTRL_INTERNAL_DISPLAY_CHANNEL_PUSHBUFFER_PARAMS`, `NV50VAIO_CHANNELDMA_ALLOCATION_PARAMETERS`.
- Dependencies: `nvrm/nvtypes.h`; consumers will need bitfield helpers/macros elsewhere to interpret the `X:Y` comments.
- Integration role: this is the binary contract for display control RPC/control paths in r570 RM support.
- Risks: duplicate defines (`NV0073_CTRL_CMD_DP_GET_CAPS` appears twice); many capabilities are encoded as raw bitfields without helper accessors, so call sites must mask/shit correctly.
- Study notes: the file mixes high-level control params with low-level channel DMA ABI, so it is both a discovery header and a submission-channel ABI source.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/engine.h`
- Purpose: canonical engine-number mapping header for RM/GSP interaction.
- Important symbols/config: `MC_ENGINE_IDX_*` namespace, `RM_ENGINE_TYPE` enum, and `NV2080_ENGINE_TYPE_*` constants.
- Dependencies: `nvrm/nvtypes.h`; used by GSP, FIFO, and engine alloc paths.
- Integration role: converts between multiple engine-identification domains: MC interrupt indices, RM engine type enums, and NV2080 control-engine types.
- Risks: comments note a pending bug/workaround for `RM_ENGINE_TYPE_NVENC3`; alias-heavy definitions (`NVDEC`, `NVJPEG`, `OFA`) can hide off-by-one mistakes in translation code.
- Study notes: `r570_gsp_xlat_mc_engine_idx()` in `gsp.c` only covers a subset of the large space defined here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/fbsr.h`
- Purpose: tiny ABI header for internal framebuffer suspend/resume init.
- Important symbols/config: `NV2080_CTRL_CMD_INTERNAL_FBSR_INIT` and `NV2080_CTRL_INTERNAL_FBSR_INIT_PARAMS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: lets kernel-side RM code pass client/system-memory handles and suspend-resume metadata address to firmware.
- Risks: small ABI surface but fully layout-sensitive because it crosses CPU/GSP boundary.
- Study notes: `bEnteringGcoffState` signals this is tied to GPU power-state transitions, not generic save/restore.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/fifo.h`
- Purpose: extracted FIFO/channel-allocation and RC-notification ABI for 570 RM.
- Important symbols/config: `NV_CHANNEL_ALLOC_PARAMS`, `NV_MEMORY_DESC_PARAMS`, many `NVOS04_FLAGS_*`, `ErrorNotifierType`, `rpc_rc_triggered_v17_02`, and constructed-falcon query structs.
- Dependencies: `nvrm/nvtypes.h`, engine type constants from other headers at use sites.
- Integration role: backing ABI for RM channel creation, notifier memory description, RC-triggered notifications, and internal FIFO controls.
- Risks: many fields are marked reserved/ignored but still part of the fixed binary layout; flag bit definitions are dense and easy to misuse.
- Study notes: the channel ABI exposes secure-channel IV/HMAC fields, which indicates the same layout must serve both ordinary and confidential-compute paths.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/gr.h`
- Purpose: extracted graphics-engine control ABI for context-buffer discovery, topology queries, scrubber handles, WAR init, and ZCULL info.
- Important symbols/config: `NV2080_CTRL_INTERNAL_STATIC_GR_GET_CONTEXT_BUFFERS_INFO_PARAMS`, `NV2080_CTRL_GPU_GET_FERMI_GPC_INFO_PARAMS`, `NV2080_CTRL_GPU_GET_FERMI_TPC_INFO_PARAMS`, `NV2080_CTRL_GR_GET_ZCULL_INFO_PARAMS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used by r570 GR support to size context buffers, enumerate GPC/TPC topology, and fetch ZCULL alignment data.
- Risks: “FERMI” naming is legacy even though used on newer chips; engine-context-property indices are raw numeric slots, so callers need stable shared interpretation.
- Study notes: `KGRAPHICS_SCRUBBER_HANDLE_*` suggests GR scrubber setup uses hard-coded handle conventions across the RM boundary.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/gsp.h`
- Purpose: core 570-series GSP/RM ABI header containing large firmware-visible structs for static info, system info, WPR metadata, SR metadata, boot args, and heap sizing constants.
- Important symbols/config: `GspStaticConfigInfo`, `GspSystemInfo`, `GspFwWprMeta`, `GSP_ARGUMENTS_CACHED`, `GspFwSRMeta`, `GSP_FMC_BOOT_PARAMS`, plus `GSP_FW_HEAP_PARAM_*` sizing constants.
- Dependencies: `nvrm/nvtypes.h` and `engine.h`.
- Integration role: central contract between Nouveau’s RM shims and GSP firmware for boot layout, topology discovery, power management, and firmware handoff.
- Risks: these are large packed ABI structs with union overlays and many firmware-interpreted offsets; any mismatch is catastrophic. Several fields are documented as TODO/misplaced, signaling inherited ABI debt.
- Study notes: `GspFwWprMeta` is the key structure to understand WPR layout; r570 code updates only selected offsets post-ACR, not the whole struct.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/msgfn.h`
- Purpose: enumerates asynchronous GSP event message IDs.
- Important symbols/config: `NV_VGPU_MSG_EVENT_*` values from `FIRST_EVENT` through `NUM_EVENTS`.
- Dependencies: `nvrm/nvtypes.h`; macro form allows inclusion into larger enum-generation flows.
- Integration role: event IDs are consumed by notification registration and dispatch code; `gsp.c` explicitly registers `GSP_POST_NOCAT_RECORD` and `GSP_LOCKDOWN_NOTICE`.
- Risks: macro-generated enums rely on include-order conventions (`E` macro override); adding/removing values changes the public event ABI.
- Study notes: the header is not just logging-related; it defines the firmware-to-host interrupt/message namespace.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/ofa.h`
- Purpose: minimal allocation ABI for OFA engine objects.
- Important symbols/config: `NV_OFA_ALLOCATION_PARAMETERS` with `size`, `prohibitMultipleInstances`, and `engineInstance`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: used directly by `r570_ofa_alloc()` to build RM allocation payloads.
- Risks: `prohibitMultipleInstances` exists in ABI but is not populated in current caller, so default-zero semantics matter.
- Study notes: the tiny struct makes `ofa.c` essentially a thin marshaling wrapper.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/rpcfn.h`
- Purpose: enumerates RM/GSP/UVM RPC function IDs used over the GSP message queue.
- Important symbols/config: `NV_VGPU_MSG_FUNCTION_*` from `NOP` through `NUM_FUNCTIONS`; notable IDs used in visible code include `GET_GSP_STATIC_INFO` and `GSP_SET_SYSTEM_INFO`.
- Dependencies: `nvrm/nvtypes.h`; macro-generated enum pattern mirrors `msgfn.h`.
- Integration role: numeric RPC function namespace shared between host driver and firmware.
- Risks: very broad ABI surface with deprecated holes and reserved slots; callers must use exact numeric IDs expected by the loaded firmware version.
- Study notes: the split between `RM`, `GSP`, and `UVM` prefixes is semantic only; all live in one flat enum.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/ofa.c`
- Purpose: r570 OFA engine allocator implementation.
- Important symbols/config: `r570_ofa_alloc()` allocates/fills `NV_OFA_ALLOCATION_PARAMETERS`; exported as `const struct nvkm_rm_api_engine r570_ofa`.
- Dependencies: `rm/engine.h`, `nvrm/ofa.h`, and generic GSP RM alloc helpers `nvkm_gsp_rm_alloc_get()/wr()`.
- Integration role: plugs OFA object creation into the r570 RM API table in `rm.c`.
- Risks: only sets `size` and `engineInstance`; if future firmware requires `prohibitMultipleInstances` or other semantics, this wrapper will under-specify the request.
- Study notes: structurally identical to many per-engine alloc shims in this subsystem.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/rm.c`
- Purpose: assembles r570 RM implementations and WPR sizing policies for different GPU families.
- Important symbols/config: five `nvkm_rm_wpr` presets (`libos2`, `libos3`, `gh100`, `gb10x`, `gb20x`), `r570_api`, and exported `r570_rm_*` impl structs.
- Dependencies: `rm/rm.h`, `nvrm/gsp.h`, and many r535/r570 API vtables defined elsewhere.
- Integration role: selects firmware heap policy and API mix-in for specific chip families; newer chips reuse many r535 engine paths but swap GSP/client/fbsr/disp/fifo/gr/OFA pieces.
- Risks: WPR constants are magic-heavy and differ subtly by family (`heap_size_non_wpr`, `rsvd_size_pmu`, `offset_set_by_acr`); wrong table selection would corrupt firmware layout.
- Study notes: this file is the generation-to-chip-family dispatch table for the RM layer.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/rm.h`
- Purpose: shared RM subsystem interface definitions spanning generic and generation-specific implementations.
- Important symbols/config: `nvkm_rm_impl`, `nvkm_rm`, `nvkm_rm_wpr`, and the large `nvkm_rm_api` vtable hierarchy for GSP/RPC/CTRL/ALLOC/client/device/fbsr/disp/fifo/engines/GR.
- Dependencies: `subdev/gsp.h`, `handles.h`, many forward declarations, and external r535/r570 symbols.
- Integration role: the abstraction boundary that lets core GSP code call family-specific RM helpers while reusing common infrastructure.
- Risks: the nested vtable structure is large and sparsely populated per generation; missing function pointers are a realistic integration hazard. ABI-sensitive typedef forward declarations (`DOD_METHOD_DATA`, etc.) must match extracted headers.
- Study notes: visible externs show r570 is an incremental fork over r535, not a fully separate implementation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/rpc.h`
- Purpose: small shared declarations for GSP RPC/message plumbing.
- Important symbols/config: `to_payload_hdr()` helper macro, `r535_gsp_rpc_poll()`, `r535_gsp_msg_recv()`, `r535_gsp_msg_ntfy_add()`, `r535_rpc_status_to_errno()`.
- Dependencies: `rm.h` and `struct nvfw_gsp_rpc` from elsewhere.
- Integration role: bridges RM-layer code to the lower-level GSP queue/message implementation.
- Risks: `to_payload_hdr()` uses `container_of` on `params`, so it assumes exact payload layout conventions.
- Study notes: this header is intentionally narrow; the actual transport mechanics are elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/tu1xx.c`
- Purpose: describes RM-facing class IDs for Turing-family GPU engines and display channels.
- Important symbols/config: `const struct nvkm_rm_gpu tu1xx_gpu` with display channel classes, usermode class, FIFO channel class/doorbell helper, and GR/CE/NVDEC/NVENC class IDs.
- Dependencies: `gpu.h`, FIFO private helpers, and `nvif/class.h` hardware class constants.
- Integration role: attached from `tu102_gsp`/`tu116_gsp` as `.rm.gpu`, giving RM code chip-specific class numbers without per-chip logic.
- Risks: pure constant table, but class mismatches would break object allocation or channel creation across the GSP RM boundary.
- Study notes: no OFA/NVJPG entry here, so those paths likely use generic engine allocation without a class constant in this table.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/tu102.c`
- Purpose: main TU102/TU10x GSP firmware loader/booter/WPR-layout implementation, with dual support for r570 and r535 firmware stacks.
- Important symbols/config: booter/fwsec constructors, `tu102_gsp_init()/fini()/reset()/oneinit()`, WPR metadata initialization, heap sizing, VGA workspace discovery, firmware-interface table `tu102_gsps[]`, and firmware macros `NVKM_GSP_FIRMWARE_BOOTER`.
- Dependencies: GSP core (`priv.h`), SEC2 falcon firmware helpers, r535 GSP common code, extracted r570/r535 RM impls, and many firmware layout constants from `rm/r535/nvrm/gsp.h`.
- Integration role: owns end-to-end TU10x GSP bring-up: firmware loading, falcon boot sequencing, WPR/heap placement, resume metadata handoff, and RM implementation selection by firmware version.
- Risks: layout code uses hard-coded alignments and region ordering; booter unload depends on register `0x1fa828`; mixed support for resume vs cold boot hinges on whether `sr.meta.data` exists.
- Study notes: `tu102_gsp_wpr_heap_size()` and `tu102_gsp_wpr_meta_init()` are the critical functions for understanding memory layout; `tu102_gsps[]` shows runtime firmware-version fallback.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/tu116.c`
- Purpose: TU116/TU117 variant wrapper reusing TU102 GSP mechanics with a different signature section and device list.
- Important symbols/config: `tu116_gsp` function table, `tu116_gsps[]`, `tu116_gsp_new()`, and booter firmware declarations.
- Dependencies: `priv.h` plus TU102-exported GSP helpers/symbols.
- Integration role: chip-specific instantiation layer for TU11x, selecting the same RM implementations (`r570_rm_tu102`, `r535_rm_tu102`) but different firmware signature section `.fwsignature_tu11x`.
- Risks: almost all behavior is inherited, so TU11x-specific quirks would need explicit overrides and currently do not exist here.
- Study notes: the file is a good example of the subsystem’s “data-only variant” pattern.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/Kbuild`
- Purpose: build manifest for the NVKM I2C subdevice and its per-generation pads/buses/AUX implementations.
- Important symbols/config: adds `base`, generation-specific device frontends, pad/bus/aux backends, and external encoder driver `anx9805.o` to `nvkm-y`.
- Dependencies: Linux kbuild.
- Integration role: determines which implementations are linked into Nouveau; notably includes both hardware-AUX and software bit-banged bus support.
- Risks: omission here would silently remove runtime support even if source exists.
- Study notes: the file reveals the layering: core + pad + bus + aux + external bridge drivers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/anx9805.c`
- Purpose: support for the ANX9805 external DP bridge’s emulated I2C bus and AUX channel.
- Important symbols/config: `anx9805_pad/bus/aux` structs, `anx9805_bus_xfer()`, `anx9805_aux_xfer()`, `anx9805_aux_lnk_ctl()`, and pad constructor `anx9805_pad_new()`.
- Dependencies: generic NVKM I2C pad/bus/AUX APIs plus register-level I2C-over-I2C access helpers `nvkm_rdi2cr()/wri2cr()`.
- Integration role: created for external outputs discovered from BIOS, exposing a downstream bus/AUX through the bridge chip instead of native GPU hardware.
- Risks: multiple fixed register sequences and polling loops with timeouts; only two chip addresses are supported; unsupported message patterns fall back to `-ETIMEDOUT`/`-ENOSYS`.
- Study notes: the bus path special-cases DDC segment and offset writes, while AUX path handles both data transfer and link training.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxch.c`
- Purpose: generic NVKM DP AUX framework, including Linux `i2c_adapter` emulation on top of AUX transactions and lifecycle helpers.
- Important symbols/config: `nvkm_i2c_aux_i2c_xfer()`, acquire/release/init/fini helpers, `nvkm_i2c_aux_xfer()`, `nvkm_i2c_aux_lnk_ctl()`, constructor/destructor logic, and `nvkm_i2c_aux_i2c_algo`.
- Dependencies: Linux I2C core, mutexes, pad switching, and backend-provided `nvkm_i2c_aux_func`.
- Integration role: shared plumbing used by all AUX-capable pads, normalizing chunking (16-byte payloads), retries, and adapter registration.
- Risks: address-only support is backend-optional; chunking assumes max 16-byte AUX payloads; enabled-state and pad-mode locking must stay consistent to avoid deadlocks or `-EBUSY`.
- Study notes: this file is the central behavior layer; backend files mostly implement `xfer` and optional `lnk_ctl`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxch.h`
- Purpose: AUX framework interface and logging helpers.
- Important symbols/config: `nvkm_i2c_aux_func`, public ctor/new/del/init/fini/xfer prototypes, backend factory declarations, and `AUX_ERR/DBG/TRACE`.
- Dependencies: `pad.h`.
- Integration role: contract between generic AUX core and per-generation/per-bridge AUX backends.
- Risks: `nvkm_i2c_aux_autodpcd()` ignores its `enable` argument and always passes `false`, which looks like a bug in this inline helper as written.
- Study notes: that `autodpcd` helper is worth double-checking against callers because both g94/gm200 backends rely on it.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxg94.c`
- Purpose: G94-era hardware AUX backend.
- Important symbols/config: `g94_i2c_aux_init()/fini()/xfer()`, `g94_i2c_aux_new_()`, and `g94_i2c_aux` function table.
- Dependencies: generic AUX core plus direct MMIO at `0x00e4xx` registers and optional `aux_autodpcd` hook.
- Integration role: implements low-level AUX transactions and interrupt-bit assignment for older GPUs using the shared AUX framework.
- Risks: “magic” handshake bits (`unksel`, `ureq`, `urep`) are undocumented; transaction retries and status decoding are register-specific and fragile.
- Study notes: return convention is mixed: negative errno on hard failure, otherwise AUX reply code derived from status bits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxgf119.c`
- Purpose: GF119-era AUX backend definition reusing g94 transfer logic but enabling address-only transactions.
- Important symbols/config: `gf119_i2c_aux` function table and `gf119_i2c_aux_new()`.
- Dependencies: `g94_i2c_aux_new_()` and `g94_i2c_aux_xfer()`.
- Integration role: thin policy variant for newer hardware semantics atop the same transaction engine.
- Risks: behavior differences are encoded only through `.address_only = true`; any deeper hardware divergence would be invisible here.
- Study notes: this is a minimal example of how the backend API abstracts only the necessary deltas.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxgm200.c`
- Purpose: GM200-era AUX backend with different register block from g94.
- Important symbols/config: `gm200_i2c_aux_init()/fini()/xfer()`, `gm200_i2c_aux_func`, `gm200_i2c_aux_new()`.
- Dependencies: generic AUX core, MMIO registers at `0x00d9xx`, and `aux_autodpcd`.
- Integration role: Maxwell/Pascal-style native AUX implementation used by gm200 pad constructors.
- Risks: same fragile magic/timeout/status-decoding pattern as g94; register offsets changed, so copy-paste drift is a risk.
- Study notes: logic is structurally parallel to `auxg94.c`, making the register map difference easy to compare.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/base.c`
- Purpose: core I2C subdevice implementation: discovery, pad/bus/AUX object graph creation from BIOS/DCB, interrupt handling, init/fini, and external encoder hookup.
- Important symbols/config: `nvkm_i2c_bus_find()/aux_find()`, `nvkm_i2c_intr_*`, `nvkm_i2c_new_()`, the `nvkm_i2c` subdev vtable, and external-driver table `nvkm_i2c_drv[]`.
- Dependencies: BIOS/DCB parsing, pad/bus/aux constructors, NVKM event framework, and Linux list management.
- Integration role: orchestrator that builds the runtime I2C topology and exposes per-connector buses/AUX channels to the rest of Nouveau.
- Risks: constructor failures are often logged and skipped rather than fatal, so runtime topology can be partially degraded; DCB type handling is table-driven and easy to miss for new hardware.
- Study notes: the second discovery pass handles external encoders separately from native buses, which is important for ANX9805 support.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bit.c`
- Purpose: software bit-banged I2C algorithm used when direct GPIO-style pad control is available.
- Important symbols/config: timing constants, `i2c_start()/stop()`, bit read/write helpers, byte get/put helpers, and exported `nvkm_i2c_bit_xfer()`.
- Dependencies: only compiled functionally under `CONFIG_NOUVEAU_I2C_INTERNAL`; otherwise returns `-ENODEV`.
- Integration role: backend for buses whose `nvkm_i2c_bus_func` provides `drive_*` and `sense_*` callbacks, and for the Linux `i2c-algo-bit` path in `bus.c`.
- Risks: timing is fixed and conservative; bus lockup recovery is limited; correctness depends on physical lines actually reflecting `sense_*` state.
- Study notes: there are two software-I2C layers in this subsystem: this internal implementation and Linux `i2c-algo-bit` integration in `bus.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bus.c`
- Purpose: generic NVKM I2C bus framework and Linux `i2c_adapter` integration for both hardware and software buses.
- Important symbols/config: pre/post transfer hooks, Linux algo wrappers, `nvkm_i2c_bus_init()/fini()/acquire()/release()/probe()`, constructor/destructor, and `NvI2C` option handling.
- Dependencies: pad arbitration, Linux I2C core, optional `i2c-algo-bit`, and bus backend callbacks.
- Integration role: normalizes bus locking and adapter registration across all GPU generations and external bridges.
- Risks: acquisition relies on pad-mode state shared with AUX; the `NvI2C` option toggles between internal bit-banging and backend `.xfer`, so config changes can alter timing/behavior substantially.
- Study notes: `nvkm_i2c_bus_probe()` temporarily mutates `udelay` for probing, which can affect fragile devices.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/bus.h`
- Purpose: bus framework interface and logging macros.
- Important symbols/config: `nvkm_i2c_bus_func`, ctor/new/del/init/fini/probe prototypes, generation-specific bus factory declarations, and `BUS_*` macros.
- Dependencies: `pad.h`.
- Integration role: shared contract between generic bus core and per-generation hardware bus implementations.
- Risks: backends can choose either line-level control or direct `.xfer`; generic code must tolerate both styles.
- Study notes: the header shows which generation-specific bus constructors exist and how little surface area they need to implement.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busgf119.c`
- Purpose: GF119 native I2C bus backend.
- Important symbols/config: register-backed SCL/SDA drive/sense helpers, `gf119_i2c_bus_init()`, `gf119_i2c_bus_func`, and `gf119_i2c_bus_new()`.
- Dependencies: MMIO at `0x00d014 + drive*0x20`, generic bus core, and `nvkm_i2c_bit_xfer()`.
- Integration role: provides pad-attached per-bus line control for Fermi/Kepler-era hybrid pads using the generic bit-banged transfer algorithm.
- Risks: constructor ignores return from `nvkm_i2c_bus_ctor()`; if adapter registration fails, the object still appears initialized.
- Study notes: nearly all actual protocol logic is delegated to `bit.c`; this file is pure GPIO/MMIO plumbing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv04.c`
- Purpose: NV04-era VGA-register-based I2C bus backend.
- Important symbols/config: drive/sense functions using VGA CRTC register access, `nv04_i2c_bus_func`, and `nv04_i2c_bus_new()`.
- Dependencies: `subdev/vga.h`, generic bus core, and bit-banged transfers.
- Integration role: oldest-style I2C implementation for legacy chips.
- Risks: uses separate drive and sense register indices from BIOS; bad BIOS data can miswire the bus.
- Study notes: this backend shows why the bus API separates drive/sense parameters.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv4e.c`
- Purpose: NV4E-style MMIO I2C bus backend.
- Important symbols/config: drive/sense helpers on `0x600800 + drive`, `nv4e_i2c_bus_func`, and `nv4e_i2c_bus_new()`.
- Dependencies: generic bus core and bit-banged transfer logic.
- Integration role: transitional backend between VGA-based and later dedicated register-block I2C implementations.
- Risks: bit masks are magic and hardware-specific; constructor also ignores `nvkm_i2c_bus_ctor()` failure.
- Study notes: functionally close to `busgf119.c` but with different signal encoding.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/busnv50.c`
- Purpose: NV50-style MMIO I2C bus backend using a lookup table of per-bus register addresses.
- Important symbols/config: `addr[]` register map, cached `bus->data`, drive/sense/init helpers, and `nv50_i2c_bus_new()`.
- Dependencies: generic bus core and bit-banged transfer path.
- Integration role: used by several pad backends including G94 shared pads.
- Risks: address table bounds-check is explicit, but constructor again ignores `nvkm_i2c_bus_ctor()` return value; cached `bus->data` assumes exclusive ownership of the register.
- Study notes: unlike `busgf119`, this backend writes the whole cached register word, not masked bits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/g94.c`
- Purpose: G94-generation I2C subdevice frontend with AUX interrupt decode/mask helpers.
- Important symbols/config: `g94_aux_stat()`, `g94_aux_mask()`, `g94_i2c` function table, and `g94_i2c_new()`.
- Dependencies: `priv.h`, `pad.h`, and generic `nvkm_i2c_new_()`.
- Integration role: supplies generation-specific pad constructors and AUX interrupt register layout to the core I2C subdevice.
- Risks: AUX interrupt handling assumes 8 channels packed in 4-bit groups; any silicon variation needs a new frontend.
- Study notes: this file is mostly “register map + constructor selection.”

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/gf117.c`
- Purpose: minimal GF117 I2C frontend.
- Important symbols/config: `gf117_i2c` only sets `.pad_x_new = gf119_i2c_pad_x_new`; `gf117_i2c_new()`.
- Dependencies: generic I2C core and GF119 pad backend.
- Integration role: lightweight generation binding where no shared-pad or AUX interrupt support is exposed here.
- Risks: absence of `.pad_s_new` and AUX hooks means functionality is intentionally narrower than GF119/GK104.
- Study notes: useful as a contrast case for how little a frontend needs when hardware routing is simple.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/gf119.c`
- Purpose: GF119-generation I2C frontend with G94-style AUX interrupt handling.
- Important symbols/config: `gf119_i2c` function table and `gf119_i2c_new()`.
- Dependencies: GF119 pad constructors plus reused `g94_aux_stat()/mask()`.
- Integration role: selects the GF119 pad/bus/AUX backends while keeping the older interrupt packing scheme.
- Risks: shared interrupt helpers imply hardware compatibility assumptions across generations.
- Study notes: the visible delta from `gf117.c` is shared-pad and AUX support.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/gk104.c`
- Purpose: GK104-generation I2C frontend with its own AUX interrupt register layout.
- Important symbols/config: `gk104_aux_stat()`, `gk104_aux_mask()`, `gk104_i2c`, `gk104_i2c_new()`.
- Dependencies: GF119 pad backends and generic core.
- Integration role: swaps only AUX interrupt MMIO addresses while keeping the rest of the stack shared.
- Risks: same packed-4-bit interrupt assumptions as G94, but at different addresses.
- Study notes: this is a clean example of generation-specific frontend specialization.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/gk110.c`
- Purpose: GK110-generation I2C frontend adding hardware auto-DPCD toggle support.
- Important symbols/config: `gk110_aux_autodpcd()`, `gk110_i2c`, `gk110_i2c_new()`.
- Dependencies: GK104 AUX interrupt helpers and GF119 pad backends.
- Integration role: exposes the `.aux_autodpcd` hook used by AUX transfer code to suppress hardware-initiated DPCD reads during software transactions.
- Risks: correct interaction depends on the inline helper in `auxch.h`, which currently looks suspicious.
- Study notes: the only visible hardware delta from GK104 is the auto-DPCD control register.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/gm200.c`
- Purpose: GM200-generation I2C frontend, with GSP-RM exclusion.
- Important symbols/config: `gm200_aux_autodpcd()`, `gm200_i2c`, and `gm200_i2c_new()` returning `-ENODEV` when `nvkm_gsp_rm(device->gsp)` is active.
- Dependencies: GM200 shared-pad backend, GK104 AUX interrupt helpers, and GSP state query.
- Integration role: native I2C subsystem frontend for GM200-class chips, but disabled when GSP RM takes ownership.
- Risks: explicit GSP gate means feature ownership is split between native Nouveau subdevs and GSP-driven RM paths.
- Study notes: this is the clearest visible sign that some low-level display/I2C functionality moves behind GSP on newer configurations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/nv04.c`
- Purpose: NV04 I2C frontend.
- Important symbols/config: `nv04_i2c` function table using `nv04_i2c_pad_new()`, and `nv04_i2c_new()`.
- Dependencies: generic I2C core and NV04 pad backend.
- Integration role: entry point binding legacy hardware to the common framework.
- Risks: minimal file; all behavior is delegated.
- Study notes: useful only as a constructor map.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/nv4e.c`
- Purpose: NV4E I2C frontend.
- Important symbols/config: `nv4e_i2c` and `nv4e_i2c_new()`.
- Dependencies: generic I2C core and NV4E pad backend.
- Integration role: generation binding for the shared framework.
- Risks: none beyond delegated backend correctness.
- Study notes: another pure constructor shim.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/nv50.c`
- Purpose: NV50 I2C frontend.
- Important symbols/config: `nv50_i2c` and `nv50_i2c_new()`.
- Dependencies: generic I2C core and NV50 pad backend.
- Integration role: binds NV50 hardware to the common framework.
- Risks: same delegated nature as other small frontends.
- Study notes: actual bus logic lives in `busnv50.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/pad.c`
- Purpose: generic pad arbitration and mode-switching layer shared by I2C and AUX buses.
- Important symbols/config: `nvkm_i2c_pad_mode[_locked]()`, `acquire()/release()`, init/fini/del/ctor/new helpers.
- Dependencies: mutexes and optional backend `.mode()` callback.
- Integration role: serializes ownership of a physical hybrid pad between I2C and AUX consumers.
- Risks: `nvkm_i2c_pad_release()` only re-applies mode when already `OFF`, which looks counterintuitive and merits inspection; incorrect mode state causes `-EBUSY` at higher layers.
- Study notes: pad state is the locking pivot for both `bus.c` and `auxch.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/pad.h`
- Purpose: pad object definition, pad ID namespace macros, pad-mode enum, backend function table, and public prototypes.
- Important symbols/config: `NVKM_I2C_PAD_HYBRID/CCB/EXT`, `enum nvkm_i2c_pad_mode`, `nvkm_i2c_pad_func`, backend constructor declarations, and `PAD_*` logging macros.
- Dependencies: `priv.h`.
- Integration role: shared type contract across pad, bus, AUX, and discovery code.
- Risks: ID namespace collisions would break lookup logic in `base.c`.
- Study notes: the separate ID spaces explain how BIOS CCB entries and external encoder pads coexist in one list.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padg94.c`
- Purpose: G94 pad backends for shared and dedicated pads, including explicit mode switching between native I2C and AUX.
- Important symbols/config: `g94_i2c_pad_mode()`, `g94_i2c_pad_s_func`, `g94_i2c_pad_x_func`, and corresponding constructors.
- Dependencies: G94 AUX backend and NV50 bus backend.
- Integration role: defines how hybrid hardware pads are programmed when claimed by I2C or AUX.
- Risks: register programming is mode-sensitive and uses hard-coded per-pad spacing; wrong `id` base would point at wrong registers.
- Study notes: shared (`_s_`) pads expose a `.mode()` callback, dedicated (`_x_`) pads do not.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padgf119.c`
- Purpose: GF119 pad backends, structurally mirroring G94 but using GF119 bus/AUX implementations.
- Important symbols/config: shared and dedicated pad function tables plus constructors.
- Dependencies: `g94_i2c_pad_mode()`, `gf119_i2c_bus_new()`, `gf119_i2c_aux_new()`.
- Integration role: hardware-generation swap-in for pad-attached bus/AUX implementations.
- Risks: shared reuse of G94 mode programming assumes compatible pad control registers for that operation.
- Study notes: only transport backends differ; mode logic is inherited.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padgm200.c`
- Purpose: GM200 pad backends with GM200-specific mode registers and AUX backend.
- Important symbols/config: `gm200_i2c_pad_mode()`, shared/dedicated pad function tables, constructors.
- Dependencies: GF119 bus backend and GM200 AUX backend.
- Integration role: Maxwell-style pad switching layer used by the GM200 I2C frontend.
- Risks: like other pad backends, correctness depends on `pad->id` mapping directly to hardware pad index.
- Study notes: this file is the pad-side counterpart to `auxgm200.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padnv04.c`
- Purpose: NV04 pad backend exposing only bus creation.
- Important symbols/config: `nv04_i2c_pad_func` and `nv04_i2c_pad_new()`.
- Dependencies: NV04 bus backend.
- Integration role: legacy pad constructor for the common I2C framework.
- Risks: no pad mode switching or AUX support exists here.
- Study notes: simplest possible pad backend.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padnv4e.c`
- Purpose: NV4E pad backend exposing bus creation through `nv4e_i2c_bus_new()`.
- Important symbols/config: `nv4e_i2c_pad_func`, `nv4e_i2c_pad_new()`.
- Dependencies: NV4E bus backend.
- Integration role: constructor glue.
- Risks: minimal.
- Study notes: pure wrapper.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/padnv50.c`
- Purpose: NV50 pad backend exposing bus creation through `nv50_i2c_bus_new()`.
- Important symbols/config: `nv50_i2c_pad_func`, `nv50_i2c_pad_new()`.
- Dependencies: NV50 bus backend.
- Integration role: constructor glue.
- Risks: minimal.
- Study notes: pure wrapper.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/priv.h`
- Purpose: private I2C subdevice definitions and frontend function table.
- Important symbols/config: `struct nvkm_i2c_func`, `nvkm_i2c_new_()`, and extern declarations for AUX interrupt helpers.
- Dependencies: public `subdev/i2c.h`.
- Integration role: ties generation frontends to the generic I2C core with callbacks for pad creation, AUX interrupt handling, and auto-DPCD control.
- Risks: `aux` is documented as “number of native dp aux channels present”; mismatches affect mask calculations in `base.c`.
- Study notes: this header cleanly separates frontend chip policy from shared implementation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/Kbuild`
- Purpose: build manifest for ICC/power-sense support.
- Important symbols/config: includes only `base.o` and `gf100.o`.
- Dependencies: kbuild.
- Integration role: enables a single generic implementation plus one frontend constructor.
- Risks: narrow build surface indicates the feature is mostly BIOS/I2C driven rather than per-chip coded.
- Study notes: unlike I2C, this subsystem has very little generation fan-out.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/base.c`
- Purpose: generic current/power-sensor discovery and reading subsystem using BIOS-described external INA sensors over I2C.
- Important symbols/config: sensor validation helpers, per-sensor read functions (`ina209`, `ina219`, `ina3221`), `nvkm_iccsense_read_all()`, sensor/rail creation, BIOS parsing in `nvkm_iccsense_oneinit()`, and sensor config writes in `init()`.
- Dependencies: BIOS extdev/ICCSENSE/power-budget tables, I2C bus lookup, and public `subdev/iccsense.h`.
- Integration role: builds a runtime list of sensors/rails and exposes aggregate power reading plus power-budget metadata.
- Risks: invalid sensor identity only marks `data_valid=false` and continues; configuration mismatches across rails on one sensor are only logged; rail readings return raw computed values without visible unit annotation in this file.
- Study notes: the subsystem is data-driven from BIOS tables; understanding BIOS entries is as important as the code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/gf100.c`
- Purpose: trivial frontend constructor for GF100-era ICC sense support.
- Important symbols/config: `gf100_iccsense_new()`.
- Dependencies: generic `nvkm_iccsense_new_()`.
- Integration role: chip binding into the subdevice table.
- Risks: none locally.
- Study notes: all behavior is in `base.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/priv.h`
- Purpose: private ICC sense types and constructors.
- Important symbols/config: `nvkm_iccsense_sensor`, `nvkm_iccsense_rail`, `nvkm_iccsense_ctor()`, `nvkm_iccsense_new_()`.
- Dependencies: public `subdev/iccsense.h` and BIOS extdev type enum.
- Integration role: shared internal model for the generic ICC sense implementation.
- Risks: rail `mohm` is only `u8`, so resistor values above 255 mΩ cannot be represented directly here.
- Study notes: sensor objects own the I2C adapter/address/config; rail objects attach conversion logic.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/Kbuild`
- Purpose: build manifest for instance-memory backends.
- Important symbols/config: includes `base.o` plus `nv04`, `nv40`, `nv50`, `gk20a`, and `gh100`.
- Dependencies: kbuild.
- Integration role: shows instmem is split by major memory architecture generations.
- Risks: no visible r570-specific file here; newer support likely reuses existing or r535-linked code.
- Study notes: `gh100.o` is the only NVIDIA-2025-stamped file in this subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/base.c`
- Purpose: generic instmem object/subdevice implementation: save/restore of preserved objects, allocation wrapping, read/write indirection, and subdevice lifecycle.
- Important symbols/config: `nvkm_instobj_save()/load()`, `nvkm_instobj_new()/wrap()`, `nvkm_instmem_boot()`, subdev `oneinit/init/fini/dtor`, and BAR2 init on first init.
- Dependencies: instmem private API, memory API, BAR subdev.
- Integration role: common base used by all instance-memory backends, including suspend/resume preservation.
- Risks: suspend buffer allocation is size-based and can fail late; zeroing path falls back to word writes if no CPU mapping exists; preserved-object handling depends on backend support.
- Study notes: bootstrapped objects are moved from `list` to `boot` so suspend/resume can treat them specially.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/gh100.c`
- Purpose: GH100-specific instmem backend adapter.
- Important symbols/config: `gh100_instmem_set_bar0_window_addr()`, `gh100_instmem` function table, and `gh100_instmem_new()`.
- Dependencies: `nvhw/ref/gh100/pri_nv_xal_ep.h`, `nv50` instmem helpers, and external `r535_instmem_new()`.
- Integration role: reuses nv50-style allocation/wrap/fini but overrides BAR0 window programming for GH100 register layout.
- Risks: very thin wrapper, so correctness depends on compatibility with reused nv50/r535 pieces.
- Study notes: the only visible hardware-specific operation is BAR0 window register encoding.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/gk20a.c`
- Purpose: Tegra GK20A instmem backend implemented on system memory, with dual DMA/IOMMU allocation strategies and cached CPU mappings.
- Important symbols/config: `gk20a_instobj_*` structures, DMA vs IOMMU acquire/release/map/dtor paths, LRU-managed `vaddr` recycling, `gk20a_instobj_new()`, and `gk20a_instmem_new()`.
- Dependencies: Tegra device hooks, MMU/IOMMU, LTC flush/invalidate, DMA API, page allocation, and generic instmem framework.
- Integration role: special-case backend for GPUs without dedicated VRAM/RAM subdevice, preserving GPU-visible contiguity and CPU coherency manually.
- Risks: high complexity around mapping lifetime, IOMMU-bit encoding, and L2 flush/invalidate semantics; destructor paths must unwind partially built objects carefully; CPU mapping pressure is capped at 1 MB and reclaimed lazily.
- Study notes: this is the densest file in the subset. The key design split is DMA-contiguous fallback vs IOMMU-backed scatter allocation with a GPU virtual aperture.
