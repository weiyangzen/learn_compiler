## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/headca7d.c`
Implements `nv50_head_func` for the `NVCA7D` display-head generation: mode timing, viewport, OLUT, cursor, dither, procamp, output-resource, and display-id programming are all emitted through pushbuf methods. Important symbols are `headca7d_*()` helpers and the `headca7d` vtable, which reuses older helpers like `headc57d_olut`, `head907d_ilut_check`, `head917d_curs_layout`, `headc37d_curs_format`, and `headc37d_static_wndw_map`. Integration role: this is the per-head backend used by atomic head state to translate `nv50_head_atom` into `NVCA7D` method packets; risks are tight coupling to hardware enums and silent ABI mismatches if reused helpers no longer match `CA7D` semantics, plus depth `0` being mapped to 24bpp by convention rather than explicit validation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/lut.c`
Manages LUT VRAM buffers and loads DRM color LUT blobs into mapped memory. `nv50_lut_load()` either uploads the blob or synthesizes a 1024-entry identity table; `nv50_lut_init()` allocates two VRAM buffers sized by display class (`257` vs `1025` entries), and `nv50_lut_fini()` tears them down. Dependencies are DRM color-management helpers and `nvif_mem_ctor_map`; study note: double-buffering is explicit via `mem[2]`, and risks are fixed-size assumptions and class-based sizing that must stay aligned with per-window/head LUT programming.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/lut.h`
Small interface for LUT buffer ownership. `struct nv50_lut` is just `nvif_mem mem[2]`, exposing init/fini/load helpers used by head/window code. Integration role is shared state between atomic color-management code and hardware-specific upload routines; risk is that all layout semantics are implicit in callers, not encoded in the type.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/oimm.c`
Dispatch layer for “overlay immediate” channel creation. `nv50_oimm_init()` probes supported overlay-immediate classes with `nvif_mclass()` and selects `oimm507b_init()`. It integrates after overlay plane creation to attach a companion immediate channel; risk is hard-coded legacy class coverage only, so unsupported newer classes fail with a logged error.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/oimm.h`
Header for overlay-immediate channel construction. It declares the generic `nv50_oimm_init()` selector and the concrete `oimm507b_init()` backend. Study note: it parallels `wimm.h`, but for overlay planes rather than general windows.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/oimm507b.c`
Implements legacy overlay-immediate channel setup. `oimm507b_init_()` creates an `nvif_object` display channel bound to `wndw->id`, maps it, and assigns a `nv50_wimm_func` (`curs507a`) into `wndw->immd`; `oimm507b_init()` is the class-specific wrapper. Integration role: gives overlay planes a minimal immediate-update path; risks are lack of error handling around `nvif_object_map()` and strong reuse of cursor-style immediate ops for overlays.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly.c`
Top-level overlay plane constructor across GPU generations. `nv50_ovly_new()` picks an overlay DMA class (`ovly507e/827e/907e/917e`), creates the plane, then immediately attaches the overlay-immediate companion via `nv50_oimm_init()`. Dependencies are `nvif_mclass()` and per-generation constructors; risk is two-step creation where a successful plane allocation followed by immediate-channel failure leaves cleanup burden to callers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly.h`
Public overlay-plane interface. It exposes generation-specific constructors, shared helpers (`ovly507e_*`, `ovly827e_ntfy_*`), supported format tables, and the common `nv50_ovly_new()`. Integration role is wiring overlay backends into the generic display code; study note: many “shared” helpers live in `ovly507e.c` and are reused upward.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly507e.c`
Implements the earliest overlay DMA window backend. `ovly507e_image_set()` and `ovly507e_scale_set()` emit `NV507E` methods; `ovly507e_acquire()` uses DRM plane-state validation and stores framebuffer bytes-per-pixel into `asyh->ovly.cpp`; `ovly507e_new_()` allocates the plane/channel and initializes notifier/semaphore offsets. Dependencies include `base507c_*` shared notification/update helpers and DRM fourcc. Risk: `SURFACE_SET_STORAGE` writes `PITCH` twice, implying field overlap by macro reuse and making correctness highly dependent on hardware bit definitions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly827e.c`
Fermi-era overlay backend extending 507e. It replaces image programming with `NV827E`, adds explicit notifier reset/wait routines that poll a BO notification slot, and broadens format support with `DRM_FORMAT_XBGR2101010`. Integration role: same plane lifecycle as 507e, but using a different hardware class and notifier ABI; risk is busy-wait timing logic and the same dual-`PITCH` field packing pattern.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly907e.c`
Kepler/Maxwell-style overlay backend using `NV907E`. Differences from 827e are mostly class-specific method enums, composition mode `OPAQUE`, an extra float format (`XBGR16161616F`), and a different interlock-data shift in `ovly907e_new()`. It reuses notifier handling from `ovly827e`; risk is continued reliance on older shared notifier semantics across class generations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/ovly917e.c`
Thin variant over `ovly907e` for a newer class. Only the format table changes, adding `XRGB2101010`, while constructor logic still delegates to `ovly507e_new_()` with `ovly907e` ops. Integration role is mostly capability declaration; risk is that class-specific behavioral differences are assumed nonexistent.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/pior507d.c`
Implements PIOR output control for `NV507D`-class cores. `pior507d_ctrl()` optionally folds hsync/vsync polarity and pixel depth from `nv50_head_atom` into a caller-supplied control word, then emits `PIOR_SET_CONTROL`; `pior507d_get_caps()` hardcodes `dp_interlace = true`. Integration role: output routing for external TMDS/TV encoder paths; risk is mixing `NV507D` and `NV837D` field macros, which assumes compatible bit layouts.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/sor507d.c`
Same pattern as `pior507d.c`, but for SOR outputs. `sor507d_ctrl()` programs `SOR_SET_CONTROL`, and `sor507d_get_caps()` hardcodes DP interlace capability. Integration role is encoder-output control for older SOR hardware; risk is again cross-class field packing (`NV507D` + `NV837D`) and capability overstatement if not all outputs truly interlace.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/sor907d.c`
Newer SOR backend for `NV907D`. Control emission is simpler: caller passes a prebuilt `ctrl`, and `get_caps()` reads actual capability bits from `disp->sync` notifier memory using `NVBO_RV32`. Integration role is a more data-driven output capability path; risk is dependence on notifier layout and `or * 2` indexing being correct for the generation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/sorc37d.c`
Modern SOR backend for `NVC37D`. `sorc37d_ctrl()` emits control words over a `c37b` push channel, and `sorc37d_get_caps()` reads a MMIO-like capability register from `disp->caps`. Integration role is the current-style output controller for newer display engines; risk is raw magic offset `0x000144 + or*8`, which is easy to drift from hardware docs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/tile.h`
Inline helpers for NV50+ tiling geometry. It defines GOB constants, computes width/height in blocks, GOB size, gobs-per-block from `tile_mode`, and tile-mode validity checks split by chipset generation. Integration role is shared math for scanout, modifiers, and blocklinear handling; risk is the API taking both `family` and `chipset`, so callers must supply the right one for the right helper.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wimm.c`
Selector for modern “window immediate” DMA channels. `nv50_wimm_init()` probes `GB202/GA102/TU102/GV100` immediate-window classes and delegates to `wimmc37b_init()`. Integration role: attaches an immediate-update side channel to primary/overlay/cursor windows after normal window creation; risk is no legacy fallback outside the listed modern classes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wimm.h`
Header for immediate window channel support. It declares `nv50_wimm_init()` plus the current backend `wimmc37b_init()`. Study note: general windows use this, while overlays additionally have `oimm*` support for older generations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wimmc37b.c`
Implements `NVC37B` immediate window updates. `wimmc37b_point()` programs output position, `wimmc37b_update()` issues an immediate `UPDATE` with interlock-with-window state, and `wimmc37b_init_()` creates the DMAC channel and records interlock data in `wndw->interlock.wimm`. Integration role: supports position-only immediate updates decoupled from the main window channel; risk is narrow functionality and dependence on shared interlock bookkeeping being correct.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndw.c`
Core plane/window state machine for NV50 display. It handles CTXDMA caching (`nv50_wndw_ctxdma_*`), notifier/semaphore/LUT/image flush sequencing, atomic check/prepare/cleanup, color-management translation, format/modifier support, panic scanout access, and generic plane object construction in `nv50_wndw_new_()` / `nv50_wndw_new()`. Dependencies span DRM atomic helpers, Nouveau BO/GEM/pinning, LUT helpers, tiling math, per-generation `nv50_wndw_func`, and immediate-channel backends; key risks are many implicit contracts in `nv50_wndw_atom`, frequent class-specific assumptions (e.g. Blackwell “no CTXDMAs”), and intricate enable/clear ordering where a wrong interlock or `set.mask` transition can break flips or color updates.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndw.h`
Central type/ABI definition for display windows. `struct nv50_wndw` holds plane state, LUT storage, main/immediate DMAC channels, notifier/semaphore offsets, and CTXDMA cache; `struct nv50_wndw_func` and `struct nv50_wimm_func` define the per-generation operation tables used throughout `wndw.c`. Integration role is the contract between generic atomic code and hardware backends; risk is broad surface area with many optional callbacks, so missing initialization can become NULL-function bugs if callers assume capability.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndwc37e.c`
Base implementation for `NVC37E` window channels. It provides CSC, ILUT programming, blending, image set/clear, notifier and semaphore methods, update/interlock emission, plane-state validation, a full supported format list, and constructor wiring. Integration role: foundational backend reused by later generations through shared helpers; risks are packed method semantics such as dual use of `SET_PLANAR_STORAGE` pitch fields and the empty `release()` hook leaving all tear-down to generic code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndwc57e.c`
Extends the base window backend for `NVC57E`. Main differences are new image params, CSC clear via explicit identity matrix, ILUT programming in a VSS/FP16-specific format via `wndwc57e_ilut_load()`, and a generation-specific modifier list. Integration role: Volta/Turing-class window path with richer color support; risks are custom fixed-point-to-FP16 conversion correctness and subtle LUT size semantics (`size` includes header and duplicated final entry).

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndwc67e.c`
Minor variant over `wndwc57e`, primarily changing `image_set()` to omit explicit memory-layout programming. It reuses all ILUT/CSC/blend/update helpers from c57e/c37e and only changes the constructor vtable. Integration role: Ampere-class window backend with small class ABI differences; risk is that sharing nearly everything hides whether omitted layout bits are truly fixed by hardware.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/wndwca7e.c`
Blackwell-era window backend for `NVCA7E`. It drops CTXDMA-style image/notifier/ILUT handles in favor of explicit physical address high/low methods, retains shared ILUT generation from c57e, and uses older `wndwc37e_update()`/blend helpers. Integration role: newest scanout window programming path; risks are strong assumptions about physical NVM addressing, separate `kind` encoding for pitch vs blocklinear, and reuse of older update logic against a new class.

## `sources/bpf-next/drivers/gpu/drm/nouveau/gv100_fence.c`
Overrides fence emit/sync operations for GV100+ channels. `gv100_fence_emit32()` releases a semaphore, inserts a system membar, and triggers a non-stall interrupt; `gv100_fence_sync32()` emits acquire-on-`>=` semaphore waits; `gv100_fence_context_new()` and `gv100_fence_create()` install these hooks on top of the older `nv84` fence framework. Integration role: adapts Nouveau’s generic fence API to the `NVC36F` channel class; risk is that ordering relies on the exact semaphore + membar sequence.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/dispnv04/i2c/ch7006.h`
Pure configuration schema for the Chrontel CH7006 external encoder. `struct ch7006_encoder_params` captures input format, clock/sync modes, output voltage, and active-detect policy passed to a `set_config` callback. Integration role is ABI between GPU-specific encoder glue and an I2C slave encoder driver; risk is undocumented members and enum values copied from datasheet assumptions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/dispnv04/i2c/encoder_i2c.h`
Defines the generic I2C-attached encoder framework. Important symbols are `nouveau_i2c_encoder_funcs`, `nouveau_i2c_encoder`, `nouveau_i2c_encoder_driver`, wrappers like `nouveau_i2c_encoder_destroy()`, and helper prototypes for mode-fixup/detect/save/restore. Integration role: separates DRM encoder plumbing from device-specific I2C encoder implementations; risk is lifetime complexity around module refs and `i2c_client` ownership.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/dispnv04/i2c/sil164.h`
Configuration schema for the Silicon Image SIL164 external TMDS encoder. `struct sil164_encoder_params` captures clock edge/width/dual-edge/pll settings plus skew tuning values. Integration role mirrors `ch7006.h`; risk is parameter validity being documented only in comments, not enforced in code here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/acr.h`
Firmware-layout header for ACR/WPR/LSB metadata. It defines multiple WPR header versions, LSB signature/header variants, and `flcn_acr_desc` structures describing protected regions, VPR, and firmware blob placement, alongside dump-function prototypes. Integration role is binary ABI documentation for parsing secure firmware blobs; risk is packed layout drift across firmware generations and lack of `__packed` on many structs that appear wire-format sensitive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/flcn.h`
Common Falcon loader/bootloader descriptor schemas. It covers `loader_config` / `_v1` and bootloader DMEM descriptors across versions, with dump prototypes. Integration role: enables subdev code to interpret firmware bootstrap payloads for Falcon microcontrollers; study note: versioning mainly switches 32-bit DMA bases to 64-bit packed forms.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/fw.h`
Minimal generic firmware header ABI. `nvfw_bin_hdr` describes top-level binary header layout, `nvfw_bl_desc` describes bootloader segments, and helper accessors return typed views from raw firmware. Integration role is common parsing entrypoint before class-specific headers; risk is callers trusting returned pointers without explicit size validation shown here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/hs.h`
Defines secure/HS firmware container headers and per-app load descriptors. It includes two header versions plus v1/v2 load-header layouts with flexible arrays. Integration role: binary parsing for high-security firmware packages; risk is flexible-array parsing correctness and version confusion because similar names differ materially.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/ls.h`
Defines low-security firmware descriptor layouts across several versions, including overlay tables and HSBL headers. Important fields are code/data offsets, overlay counts, compression flags, and secure bootloader presence in v2. Integration role is firmware metadata parsing for LS falcons; risk is large fixed overlay arrays (`64`) and version-specific semantic changes hidden behind similarly named fields.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/pmu.h`
Message/command ABI for PMU firmware, especially ACR bootstrap flows. It defines `nv_pmu_args`, init message layout, and command/message structs for WPR init and single/multi-falcon bootstrap. Integration role: host-driver to PMU microcode protocol; risk is exact binary layout sensitivity and undocumented fields like `pad`/`reserved`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvfw/sec2.h`
Message/command ABI for SEC2 firmware, again focused on init and ACR bootstrap. It includes base and v1 init messages plus v0/v1 bootstrap command/message variants and unit IDs that changed across protocol versions. Integration role is host-driver/SEC2 IPC contract; risk is multiple near-identical versions with unknown fields (`unkn*`) that callers must preserve precisely.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl0039.h`
Hardware method definitions for a memory-to-memory format/copy class. It exposes DMA context setup, source/destination offsets/pitches, line sizing, format packing, and buffer notification mode. Integration role is low-level register/method ABI consumed by pushbuf builders elsewhere; risk is pure macro API with no type safety.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl006c.h`
Defines DMA pushbuffer control words: PUT/GET pointers, method descriptor bitfields, data words, and jump format. Integration role is foundational for command submission code; study note: these macros describe the encoding consumed by `PUSH_MTHD`-style helpers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl006e.h`
Tiny class header exposing `SET_OBJECT` and reference methods. Integration role is likely generic notifier/reference plumbing for channels; risk is lack of contextual comments, so callers must already know class semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl176e.h`
Very small semaphore-method header. It names the object-binding, semaphore DMA handle, offset, acquire, and release registers. Integration role is command ABI for semaphore operations on this class; low risk aside from usual macro-only brittleness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl206e.h`
Defines secondary DMA opcodes for long jump and call encodings. Integration role is lower-level pushbuffer encoding support for newer DMA engines. Study note: this complements `cl006c.h` rather than defining a full object class.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl502d.h`
Large 2D engine class definition for NV50-style blit/render ops. It exposes context DMA binds, source/destination formats/layouts, ROP/blend operations, solid primitives, CPU upload paths, and memory-to-memory pixel transfer methods. Integration role is binary ABI for software 2D acceleration or display helper engines; risk is sheer surface area and duplicate-looking format enumerations that must stay bit-accurate.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl5039.h`
Defines an NV50 memory-to-memory format class with blocklinear/pitch source-destination setup, dimensions, offsets, pitch, and buffer notification. Integration role: low-level copy/format engine ABI, especially relevant to tiling-aware transfers. Risk is hardware-layout sensitivity and duplicated concepts across older `cl0039.h`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl507a.h`
Cursor/immediate-related method definitions. It exposes free-space accounting, `UPDATE` interlock with core, and cursor hot-spot output coordinates. Integration role is hardware ABI reused by immediate cursor/window logic such as `curs507a`; risk is minimal but semantics depend on external channel ownership rules.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl507c.h`
Core base window/channel class header for older display engines. It defines notifier layout, DMA opcode encodings, present/semaphore/notifier/base-LUT processing methods, and surface/image programming fields. Integration role is central ABI for helpers like `base507c_*` and older window/image code; risk is dense bitfield reuse where one macro name may represent multiple packed meanings.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl507d.h`
Massive display-core class header for older heads/outputs. It covers update/notifier control, DAC/SOR/PIOR ownership, head timing/state, cursor, dither, procamp, viewport, LUT, base/overlay usage bounds, and more. Integration role is the hardware contract behind `pior507d`, `sor507d`, legacy head programming, and capability notifiers; risk is cross-generation field reuse by C code, which assumes strict compatibility.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl507e.h`
Overlay-channel class ABI. It defines present control, ISO DMA handle, input/output geometry, composition mode, and surface storage/format/color-space fields. Integration role is directly consumed by `ovly507e.c` and as the semantic baseline for later overlay classes; risk is narrow format list and packed storage semantics that are easy to misuse.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl826f.h`
Semaphore/interrupt class definitions for a newer engine. It provides upper/lower semaphore address, payload, operation modes (`ACQUIRE/RELEASE/ACQ_GEQ`), non-stalled interrupt, and semaphore DMA context. Integration role is likely shared by fence/sync command emitters; risk is no surrounding comments on ordering guarantees.

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/cl827c.h`
Display/base window class header for a later generation. It defines present control, ISO DMA bindings, processing/conversion, and surface/image storage/format fields, broadly paralleling `cl507c.h` with generation-specific differences. Integration role is ABI for newer scanout/image programming helpers; risk is similar to other class headers: correctness depends entirely on exact bitfield use by callers.
