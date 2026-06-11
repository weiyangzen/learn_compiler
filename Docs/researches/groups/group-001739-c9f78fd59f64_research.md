## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/ior.h`
Defines the core display output-resource abstraction `struct nvkm_ior` for DAC/SOR/PIOR blocks, including armed/async state, DP/TMDS side state, and the per-generation vtable `struct nvkm_ior_func`. It centralizes per-output capabilities such as routing, power, link training, HDMI infoframes/audio, HDA, and backlight, and exports the constructor/find helpers plus many generation-specific implementations. Dependencies are `priv.h`, `nvkm_disp`, `nvkm_outp`, and AUX/I2C types; integration-wise, this is the contract every display-generation file fills in. Risk/study point: much behavior is encoded in function-pointer availability and bitfield state (`proto_evo`, `link`, `head`), so bugs often come from partial vtable population or mismatched armed vs async state.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/mcp77.c`
Provides the MCP77 display-engine descriptor by composing mostly NV50/G94-era helpers into a chipset-specific `mcp77_disp` and a SOR vtable `mcp77_sor`. The only local logic is `mcp77_sor_new()`, which instantiates a non-HDA SOR, and `mcp77_disp_new()`, which hands the assembled ops table to `nvkm_disp_new_()`. Dependencies are the shared `chan`, `head`, and `ior` layers plus NVIF class constants; integration role is “bind known-good building blocks for this chipset.” Risk is low locally, but correctness depends entirely on the selected shared helpers matching MCP77 hardware assumptions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/mcp89.c`
Same pattern as `mcp77.c`, but MCP89 adds a custom DP function table `mcp89_sor_dp` and enables HDA on SORs. The display-function table switches root/user classes to GT214 values and uses `gt215_*` HDMI/backlight/HDA helpers, reflecting a newer feature set layered on G94-style core display logic. Integration-wise this is a generation-assembly file, not an algorithmic one. Study note: the only materially new detail is lane order `{3,2,1,0}` and HDA-capable SOR allocation; if audio or DP routing misbehaves, this is where the per-chip choice is made.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/nv04.c`
Implements the pre-NV50 display path: two simple heads, basic vblank enable/disable, scan position/state reads from legacy MMIO, and a compact interrupt handler for CRTCs plus optional PVIDEO interrupts. `nv04_disp_new()` creates the engine then explicitly instantiates exactly two heads, unlike later capability-probed designs. Dependencies are minimal (`priv.h`, `head.h`, NVIF class IDs); integration role is legacy display support before EVO/NV50 abstractions. Risks: hard-coded MMIO addresses and fixed two-head assumption make this code fragile to reuse but easy to audit.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/nv50.c`
This is the main NV50-era display implementation: PIOR/SOR/DAC object behavior, head state accessors, display channel setup, method-dump utilities, interrupt/supervisor handling, VBIOS-driven IED script execution, output/connector discovery, and engine init/oneinit. Important symbols include `nv50_*_func` tables, `nv50_disp_super_*` supervisor stages, channel descriptors (`nv50_disp_core`, `nv50_disp_base`, etc.), and `nv50_disp_oneinit()` which enumerates heads/ORs, allocates instance memory/RAMHT, parses DCB outputs, builds connectors, and enforces identity-mapped SORs for panels. Dependencies span BIOS/DCB/init/pll, devinit, I2C, MMU, timer, DP/outp/conn/head/ior internals, making this a hub that glues firmware tables to runtime MMIO programming. Major risks are concurrency/state ordering around `arm` vs `asy`, supervisor phase sequencing, many chipset-specific magic registers, and fallback heuristics in connector and OR assignment; this file is the key study target for NV50 display bring-up.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/outp.c`
Implements output-path ownership and routing policy between logical outputs (`nvkm_outp`) and physical output resources (`nvkm_ior`). Core logic is `nvkm_outp_acquire_or()` plus helpers for protocol/type translation, HDA-aware OR selection, boot-state inheritance, detect, and temporary OR acquisition for backlight/load-detect operations. Dependencies include connector/DP/IOR logic, GPIO/I2C, DCB output metadata, and the display lists of outputs/IORs; integration role is to arbitrate scarce ORs and synchronize routing via `nvkm_outp_route()`. Risks: selection policy mixes current armed state, identity constraints, HDA preference, and routing capability, so subtle regressions can arise when boot firmware leaves unexpected routes active.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/outp.h`
Declares `struct nvkm_outp`, the logical display output object, with shared DCB metadata plus LVDS- and DP-specific runtime state, I2C/AUX pointers, acquisition flags, and its method table `struct nvkm_outp_func`. Important configuration fields are `identity`, `acquired`, `ior`, DP link-training state (`lt`, `dpcd`, rate table), and the DP method hooks (`aux_xfer`, `train`, `drive`, MST ID management). It depends on BIOS/DCB/DP headers and is the ABI between output-specific implementations and generic uAPI wrappers. Study note: the header shows where per-output mutable state lives; many `uoutp.c` methods mutate this structure rather than hardware directly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/priv.h`
Private display-engine umbrella header exposing `struct nvkm_disp_func`, lifecycle helpers, supervisor hooks, interrupt helpers, and userspace object constructors. It defines the per-generation plug points for heads/windows/DAC/SOR/PIOR enumeration and creation, plus the exported user-class table used by `udisp.c`. Dependencies are core engine/enum types and forward declarations only; integration role is to define the internal display-engine interface boundary. Risk is mostly architectural: many generation files only populate subsets of this table, so reading call sites is necessary to know which hooks are mandatory vs optional.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/tu102.c`
Implements TU102/Turing display specifics: SOR DP VCPI programming, DP link setup, HDA capability probing, and a distinct display-init sequence that populates capability mirrors and interrupt masks in newer register space. `tu102_sor` mixes GM200 routing, GV100 state/HDMI/HDA, GF119 clocking, and custom TU102 DP ops; `tu102_disp_new()` optionally routes to `r535_disp_new()` when GSP RM is active. Dependencies include GSP, timer, GPU object support, and older display helpers; integration role is a late-generation display backend with different ownership/interrupt model. Risk/study point: init is register-heavy and assumes specific capability copy flows and interrupt tree programming, so it is a prime place for hardware-version skew.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/uconn.c`
Userspace-facing connector object implementation: constructor maps internal connector types to NVIF connector types, destructor clears ownership, and uevent wiring maps plug/unplug/IRQ subscriptions onto GSP RM events, AUX events, or GPIO HPD events depending on platform/output shape. Important helpers are the three event translators and `nvkm_uconn_uevent()`, which finds a representative `nvkm_outp` for a connector and chooses the backing event source. Dependencies include `core/event`, GPIO, I2C, and connector/output internals. Risks are mismatches between connector type and event source, especially the explicit DP IRQ hack exceptions and the assumption that one matching outp is enough to represent a connector.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/udisp.c`
Implements the top-level userspace display object. `nvkm_udisp_new()` enforces single-open semantics for the display client object and returns connector/output/head bitmasks; `nvkm_udisp_sclass()` exposes child classes in a fixed order before delegating to generation-specific `disp->func->user[]` entries. Dependencies are `conn.h`, `head.h`, `outp.h`, and NVIF display args. Integration role is small but critical: it is the root discovery surface for userspace NVIF display enumeration. Risk is low, but the fixed sclass ordering is ABI-sensitive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/uhead.c`
Userspace head object supporting vblank events and the `SCANOUTPOS` method. `nvkm_uhead_mthd_scanoutpos()` snapshots timing state via `head->func->state()`, rejects unsupported pre-NV50 cases by returning `-ENOTSUPP`, and timestamps scanout position reads around `rgpos()`. Dependencies are head internals, core events, and NVIF head interfaces. Integration role is narrow: expose DRM-relevant scanout/vblank data safely. Study note: this is a clean example of how NVIF methods bridge directly to internal function tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/uoutp.c`
Large userspace method dispatcher for output objects, covering acquire/release/inherit, detect/EDID, backlight, LVDS flags, HDMI/infoframes/HDA ELD, and DP AUX/training/SST/MST control. It gates most hardware-affecting calls behind `disp->super.mutex`, splits no-acquire vs acquired-only methods, and writes into `nvkm_outp` runtime state for later training/programming. Dependencies include DP/head/IOR internals and NVIF output method structs; integration role is the main userspace control plane for modeset-adjacent output operations. Risks are high around lock ordering and state validity: many methods assume `outp->ior` and the relevant per-output/per-ior function pointers are already correctly established.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/disp/vga.c`
Low-level VGA register access helpers for legacy hardware, abstracting port reads/writes and head-selection quirks through MMIO windows. Important symbols are `nvkm_rdport/wrport`, indexed register helpers (`rdvgas`, `rdvgag`, `rdvgac`), lock/unlock, and owner selection (`nvkm_rdvgaowner`, `nvkm_wrvgaowner`) including chipset-specific tied-head behavior. Dependencies are only the VGA subdev/device layer. Risk is entirely in the hardware-specific conditionals and legacy CR44/tied-mode semantics; this is classic “don’t touch lightly” glue.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/Kbuild`
Build manifest for the DMA engine and its per-generation/user-object implementations. It shows the engine is split between core object plumbing (`base.o`, `user.o`) and chipset-specific object constructors/binders (`usernv04.o`, `usergv100.o`, etc.), which is useful for locating ABI-relevant behavior. Risk/study note: no logic here, but it reveals supported architecture families and separation of kernel-engine vs userspace class code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/base.c`
Core DMA-engine registration: exposes three generic NV DMA classes, routes object creation through `dma->func->class_new`, and wires the engine into both device-oclass and FIFO sclass enumeration. `nvkm_dma_new_()` allocates the engine wrapper and calls `nvkm_engine_ctor()`. Dependencies are client/FIFO core and NVIF class IDs; integration role is the small dispatch layer shared by all DMA engines. Risk is low; errors usually come from generation-specific `class_new` callbacks rather than this file.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/gf100.c`
Minimal generation shim selecting `gf100_dmaobj_new` as the DMA class constructor for GF100-era hardware. Its only role is to bind the generic engine framework to the correct object-format implementation. Risk is negligible locally.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/gf119.c`
Same pattern as `gf100.c`, but targeting `gf119_dmaobj_new`. This file’s importance is just generation dispatch. Behavior lives elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/gv100.c`
Same one-function generation wrapper, selecting `gv100_dmaobj_new` for Volta-class hardware. Useful as an index point when tracing object layout evolution. No local algorithmic risk.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/nv04.c`
Legacy DMA-engine wrapper selecting `nv04_dmaobj_new`. Integration role is to attach NV04-style DMA object semantics to the shared engine framework. No local complexity.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/nv50.c`
NV50-era DMA-engine wrapper selecting `nv50_dmaobj_new`. Like the other wrappers, it is structurally trivial and generation-identifying rather than behavioral. Risk is only miswiring to the wrong constructor.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/priv.h`
Private DMA-engine header defining `struct nvkm_dma_func` and `struct nvkm_dmaobj_func`, plus the engine constructor prototype. It establishes the split between engine-level class creation and object-level GPU-object binding. Dependencies are the public DMA engine header. Study note: this file is the contract to read before comparing `usernv04.c` vs `usergv100.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/user.c`
Shared DMA object userspace plumbing: `nvkm_dmaobj_ctor()` unpacks `nv_dma_v0`, validates `start <= limit`, translates NVIF target/access enums into internal memory target/access constants, and installs object ops including `bind`. It also provides `nvkm_dmaobj_search()` for handle lookup from clients. Dependencies include client/object/gpuobj/fb core and NVIF unpack helpers. Risks: ABI validation and enum translation are centralized here, so mistakes propagate to every generation-specific DMA object implementation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/user.h`
Declares the shared DMA object constructor and all per-generation `*_dmaobj_new()` entry points. It is a simple index header tying object implementations to the engine wrappers. No logic, but useful for dependency tracing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergf100.c`
GF100 DMA object implementation: extends `nvkm_dmaobj` with `flags0/flags5`, builds a 24-byte GPU object in `gf100_dmaobj_bind()`, and derives format bits from `gf100_dma_v0` or defaults when no extra args are provided. Important configuration axes are `kind`, `priv/user`, target encoding, and access encoding; the code also programs upper address bits into packed fields. Dependencies are the shared DMA ctor and GPU object helpers. Risks are in hardware-format bit packing and permissive defaulting when `size == 0`, which can mask caller omissions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergf119.c`
GF119 DMA object implementation with a different 24-byte format: bind writes shifted start/limit values and a single `flags0`, and ctor parses `page`/`kind` or defaults based on whether the target is VM. A notable comment says PCI/VM-style objects are not fully understood and are only used for pushbuf representation on these chipsets. Dependencies mirror other DMA object files. Risk is explicit: target support is incomplete by design, so extending usage beyond current paths would need hardware-format research.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usergv100.c`
GV100 DMA object format: bind writes 64-bit shifted start/limit split across five dwords, and ctor derives compact boolean-ish `kind`/`page` flags plus a forced RW bit. Only VRAM/PCI/PCI_NOSNOOP targets are accepted; VM is not. Integration role is modern DMA object layout for Volta+. Risk: the argument struct reused is `gf119_dma_v0`, so ABI compatibility depends on matching field layout rather than a dedicated GV100-specific struct.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usernv04.c`
NV04 DMA object implementation: supports “clone” VM objects by wrapping page-table state on nv04 MMU, otherwise binds a 16-byte object with legacy flags and offset/adjust packing. It force-converts VM targets to PCI/RW semantics on this generation and encodes target/access into `flags0/flags2`. Dependencies include MMU/VMM internals and GPU object helpers. Risks are high relative to later files because of clone mode, page-table peeking, and legacy packed hardware format.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/dma/usernv50.c`
NV50 DMA object implementation, structurally similar to GF100 but with NV50-specific fields: `priv`, `part`, `comp`, and `kind` become `flags0/flags5` hardware bits. Defaults depend on whether the object targets VM vs non-VM, and ctor validates narrow ranges before encoding target/access. Dependencies are standard DMA/GPU object helpers plus NVIF unpacking. Study note: compare this with `usergf100.c` to see how compressed/tagged memory semantics evolved.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/falcon.c`
Generic Falcon microcontroller engine framework: enumerates supported classes, allocates context objects, handles Falcon interrupts, loads firmware (self-bootstrapping or split code/data), uploads code/data to Falcon memory or backing VRAM, and starts execution. Important symbols are `nvkm_falcon_oneinit()`, `nvkm_falcon_init()`, firmware naming conventions (`nouveau/nv%02x_fuc%03x*`), and state fields like `version`, `secret`, `code.limit`, `data.limit`, `core`, and `external`. Dependencies span firmware loading, MC/timer/FIFO/channel lookup, GPU memory, and the engine framework. Risks are substantial: firmware selection/upload path differs by Falcon generation, memory limits are hardware-derived, and failures can leave engines unbootable.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/Kbuild`
Build manifest for FIFO support, showing the large split between common scheduling/channel/runlist infrastructure and per-generation backends from NV04 through GB202. It is useful for mapping architectural eras: older chips have monolithic FIFO backends, newer ones add runlist/runqueue abstractions and user object files. No runtime logic.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/base.c`
Core FIFO engine framework: class dispatch for channel groups/channels, lifecycle (`oneinit/init/fini`), runqueue/runlist construction, interrupt registration, non-stall event setup, BAR1 USERD allocation, and `NV_DEVICE_HOST_*` info queries. Important symbols are `nvkm_fifo_new_()`, `nvkm_fifo_oneinit()`, `nvkm_fifo_init()`, and the function-table hooks in `struct nvkm_fifo_func`. Dependencies are extensive: runl/runq/chid/channel, BAR/MMU/MC, NVIF class methods. Risks center on complex initialization order and optional hook combinations; this is the architectural hub for FIFO scheduling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/cgrp.c`
Implements channel groups (`nvkm_cgrp`) and shared per-engine/per-address-space context lifetimes via `nvkm_ectx`, `nvkm_vctx`, and refcounted getters/putters. It creates engine objects lazily, allocates/binds subcontexts on demand, tracks VMM engine references for MMU invalidation, and manages group IDs when hardware channel groups exist. Dependencies include `chan`, `chid`, `runl`, GPU object and VMM support. Risks are concurrency and lifetime heavy: refcounts, list membership, and cross-links between group, engine, channel, and VMM must stay consistent.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/cgrp.h`
Declares the data structures and APIs for channel groups and their context layers. Important fields are `hw`, `id`, `ectxs`, `vctxs`, `mutex`, and the runlist/group relationship; it also defines RC state values and tracing macros. Integration role is the shared ownership model underneath modern FIFO scheduling. Study note: this header explains why channels can share engine contexts even when userspace does not explicitly create TSGs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chan.c`
Core channel-management logic: per-channel context acquisition/release, engine-context binding, preemption, insertion/removal from runlists/groups, error/block/allow state, lookup by instance or channel ID, and the generic channel constructor `nvkm_chan_new_()`. Key dependencies are `cgrp`, `chid`, `runl`, RAMHT, MMU, and DMA object binding; integration role is bridging abstract channel descriptors to allocated instance memory, USERD, RAMFC, pushbuffer context DMA, and scheduler placement. Risks are high due to lock/refcount interactions, blocking/preemption sequencing, and constructor validation rules that must match each generation’s `nvkm_chan_func`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chan.h`
Declares `struct nvkm_chan_func`, `struct nvkm_cctx`, and the generic channel APIs. The function table splits channel requirements into instance block, USERD, RAMFC, and runtime controls (`start/stop/preempt/doorbell_handle`), which is the main template per-generation FIFO backends fill in. This header is the quickest way to understand what a chipset-specific channel file must provide. Risk is architectural only: many invariants are enforced in `nvkm_chan_new_()` against this structure.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chid.c`
Implements the generic channel-ID allocator and its event container. `nvkm_chid_get()`/`put()` manage a bitmap and `data[]` pointer array under lock, while `nvkm_chid_new()` pre-reserves ID ranges and initializes an event object. Dependencies are only core event and allocation primitives. Risk is low but correctness-critical because many fast-path interrupt lookups depend on `chid->data[id]` being coherent with the bitmap.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chid.h`
Header for channel-ID allocator state. It exposes reference management, get/put, and constructor functions, plus the shape of `struct nvkm_chid` with bitmap-backed allocation and event support. Integration role is shared infrastructure for channel lookup and userspace channel events. No algorithmic risk here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/g84.c`
G84 FIFO backend: defines channel RAMFC format/bind path, engine-context bind behavior for several engines, non-stall interrupt enable/disable helpers, runlist composition, and the chipset `nvkm_fifo_func`. Important symbols are `g84_chan_ramfc_write()`, `g84_ectx_bind()`, `g84_fifo_runl_ctor()`, and the selected user class `G82_CHANNEL_GPFIFO`. Dependencies include NV50-era common FIFO helpers, timer, and RAMHT. Risks are concentrated in engine-specific context pointer programming and magic RAMFC fields; this is representative of pre-runqueue, fixed-engine-layout FIFO hardware.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/g98.c`
Small G98 FIFO variant that reuses most G84/NV50 infrastructure but changes runlist engine membership to MSPPP/CE/MSPDEC/SEC/MSVLD-style engines. Integration role is hardware-topology specialization rather than new algorithms. Risk is mostly wrong engine mapping rather than local logic bugs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/ga100.c`
Ampere FIFO backend and one of the most complex files here: defines channel doorbells/start-stop/unbind/RAMFC format, channel-group preemption, engine context-ID decoding and nonstall hookup, runqueue idle/intr handling, runlist pending/commit/block/allow/preempt logic, VFN interrupt registration, and FIFO-wide nonstall/runlist construction from `top` topology data. Dependencies include GSP/VFN/TOP/GPU object/runq/runl/cgrp infrastructure and reused helpers from earlier gens. Integration role is the modern scheduling backend with explicit runlists, PBDMAs, per-runlist interrupts, and forced hardware channel groups. Risks are high: interrupt-tree decoding, topology-driven runlist creation, and hardware context state decoding are all delicate and central to GPU scheduling correctness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/ga102.c`
Thin GA102 wrapper around the GA100 FIFO architecture, with the same function table and optional `r535_fifo_new()` path when GSP RM is active. Its role is platform selection rather than implementation. Risk is low locally; behavior follows GA100.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/gb202.c`
Very small Hopper/Blackwell-era extension providing `gb202_chan_doorbell_handle()`, which sets `BIT(30)` and encodes runlist ID plus channel ID. It depends on existing GA100-style channel/runlist structures and likely exists to override doorbell ABI/format for newer hardware. Study note: this is a good example of late-generation changes being isolated to a tiny hardware-format hook; risk is solely wrong bit encoding.
