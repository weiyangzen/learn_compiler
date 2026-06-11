## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base917c.c`
- Purpose: defines the base window format table for class `917c` and exposes `base917c_new()`, a thin constructor wrapper over `base507c_new_()`.
- Key details: `base917c_format[]` lists supported DRM pixel formats, including 8-bit indexed, 16/32-bit RGB, 10-bit, and FP16 variants; `interlock_data` is `0x00000002 << (head * 4)`. Integration depends on `base.h`/`atom.h` and the shared `base907c` function table. Risk/study note: this file is policy-only; correctness hinges on the format list and head-specific interlock bit layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core.c`
- Purpose: generic core-channel lifecycle and GPU-generation dispatch. `nv50_core_new()` probes supported EVO core channel classes with `nvif_mclass()` and selects the matching `core*new()` implementation; `nv50_core_del()` destroys the DMA channel and frees the object.
- Important symbols: the ordered `cores[]` table is the compatibility map from hardware class constants to constructor functions. Integration role: this is the top-level bridge from `disp.c` into generation-specific core backends. Risk/study note: class ordering matters because first supported match wins.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core.h`
- Purpose: central interface for display core backends. `struct nv50_core` holds the active function table, owning `nv50_disp`, DMA channel, and `assign_windows` state; `struct nv50_core_func` defines the per-generation ops surface for init, caps, notifier handling, update, window ownership, head ops, CRC ops, and output ops.
- Dependencies: pulls in `disp.h`, `atom.h`, `crc.h`, and encoder types. Integration role: this header is the contract used across `disp.c`, head code, CRC code, and output-path control. Risk/study note: many generation files reuse older helpers through this table, so behavioral differences are mostly encoded by selected function pointers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core507d.c`
- Purpose: baseline implementation for legacy core DMA channel behavior: update submission, notifier polling/init, capability reads, channel init, and allocation.
- Important symbols/config: `core507d_update()` emits `SET_NOTIFIER_CONTROL` and `UPDATE`; `core507d_caps_init()` uses `NV50_DISP_CORE_NTFY` in the shared sync BO; `core507d_new_()` allocates `struct nv50_core` then calls `nv50_dmac_create()`. Dependencies include `push507c`, `cl507d`, `nouveau_bo`, and `head507d`/output func tables. Risk/study note: notifier timeout paths log but `core507d_caps_init()` still returns `0`, so missing caps completion is not fatal here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core827d.c`
- Purpose: generation adapter for `827d` by reusing `507d` core logic with a different head function table.
- Key details: `core827d` swaps in `head827d` while retaining `core507d_*` init/update/notifier/caps helpers and `dac507d`/`sor507d`/`pior507d`. Integration role: minimal specialization layer. Risk/study note: behavior divergence from `507d` is intentionally narrow and isolated to head programming.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core907d.c`
- Purpose: `907d` specialization, mainly for caps notifier layout and newer head/output/CRC ops.
- Important symbols: `core907d_caps_init()` polls `NV907D_CORE_NOTIFIER_3.CAPABILITIES_4.DONE` instead of the older notifier field; function table selects `head907d`, `dac907d`, `sor907d`, and `crc907d` under `CONFIG_DEBUG_FS`. Risk/study note: capability read path still reuses `core507d_read_caps()`, so only the completion format differs here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core917d.c`
- Purpose: `917d` backend built by combining `907d`-era caps/CRC behavior with `917d` head programming.
- Key details: function table uses `core907d_caps_init`, `head917d`, `dac907d`, `sor907d`, and `crc907d`. Integration role: lightweight generation step for Maxwell/Pascal-like hardware classes. Study note: most core semantics are inherited; cursor/head capabilities are where this backend meaningfully differs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/corec37d.c`
- Purpose: Volta-era core backend with different notifier format, caps object mapping, explicit window ownership programming, and updated update/init sequences.
- Important symbols/config: `corec37d_wndw_owner()` assigns eight windows to heads via `WINDOW_SET_CONTROL(i)`; `corec37d_update()` uses cursor/window interlock arrays; `corec37d_caps_init()` constructs/maps a `dispCaps` object using `caps_class = GV100_DISP_CAPS`; `corec37d_init()` programs per-window format/usage bounds and sets `assign_windows = true`. Risk/study note: several `windows = 8 /*XXX*/` constants are hardcoded, so scaling assumptions are embedded.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/corec57d.c`
- Purpose: Turing/Ampere-style core init variant using `c57d` registers but sharing Volta notifier/caps/update/window-owner logic.
- Key details: `corec57d_init()` programs `WINDOW_SET_WINDOW_*_USAGE_BOUNDS` with `ILUT_ALLOWED` instead of earlier `INPUT_LUT` naming; function table keeps `caps_class = GV100_DISP_CAPS`, `corec37d_*` notifier/update helpers, `headc57d`, and `crcc57d`. Risk/study note: core init is the main changed codepath; most synchronization behavior remains inherited from `c37d`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/coreca7d.c`
- Purpose: Blackwell-era core backend with physical-address-based notifier/CRC plumbing and expanded head/window/tile setup.
- Important symbols: `coreca7d_update()` writes notifier surface physical address (`SET_SURFACE_ADDRESS_*_NOTIFIER`) instead of relying on CTXDMAs; `coreca7d_init()` configures 8 windows and 4 heads, sets `WINDOW_SET_PHYSICAL(i)`, `HEAD_SET_TILE_MASK(i)`, and `TILE_SET_TILE_SIZE(i)`, then marks `assign_windows = true`. Dependencies: `pushc97b`, `clca7d`, `nouveau_bo`, shared `corec37d_*` notifier/caps helpers. Risk/study note: hardcoded `windows = 8, heads = 4` and physical-address semantics are the main ABI-sensitive shifts.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crc.c`
- Purpose: generic CRC capture framework for heads under `CONFIG_DEBUG_FS`: source parsing, atomic state transitions, vblank-time data harvesting, notifier-context flipping, debugfs tuning, and memory/context allocation.
- Important symbols/config: `nv50_crc_sources[]`; `nv50_crc_atomic_*` helpers coordinate stop/init/release/start across atomic commits; `nv50_crc_set_source()` allocates two notifier contexts and commits source changes; `flip_threshold` is user-tunable via debugfs but capped by backend defaults. Dependencies span DRM atomic/vblank/debugfs, `core->func->crc`, connector/output typing, MMU/mem allocation, and hardcoded object handles from `handles.h`. Risk/study note: locking is subtle (`disp->mutex`, `crc->lock`, modeset locks, vblank work); comments document unavoidable one-frame loss during context flips.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crc.h`
- Purpose: CRC public interface and data model, compiled out entirely when `CONFIG_DEBUG_FS` is disabled.
- Key details: defines user-visible CRC sources, hardware source types, notifier context objects, backend vtable `nv50_crc_func`, and runtime state `nv50_crc`. Integration role: shared contract between head atomic code, core backends, and per-generation CRC implementations. Study note: the `#else` side replaces the API with no-op stubs, so callers can stay unconditional.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crc907d.c`
- Purpose: `907d` CRC backend describing notifier memory layout and hardware programming for older post-Fermi heads.
- Important symbols: packed `struct crc907d_notifier` with `CRC907D_MAX_ENTRIES = 255`; `crc907d_set_src()` selects SOR/PIOR/DAC/RG/SF sources and binds `HEAD_SET_CONTEXT_DMA_CRC`; `crc907d_ctx_finished()` decodes overflow bits from notifier status. Integration role: plugged into `core907d`/`core917d`. Risk/study note: `get_entry()` always reads `output_crc[0]`; source-specific interpretation is intentionally narrow here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcc37d.c`
- Purpose: Volta-family CRC backend with larger notifier format and RG-vs-output CRC entry selection.
- Key details: `crcc37d_set_src()` programs `HEAD_SET_CRC_CONTROL` and DMA handle; `crcc37d_get_entry()` switches between `rg_crc` and `output_crc[0]`; `crcc37d_ctx_finished()` interprets more overflow sources than `907d`. Dependencies: `crcc37d.h` packed layout, `pushc37b`, `clc37d`. Study note: `CONTROLLING_CHANNEL` is encoded as `i * 4`, unlike later backends that use `CORE`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcc37d.h`
- Purpose: shared ABI description for Volta/Turing/Blackwell CRC notifier memory.
- Important symbols: `CRCC37D_MAX_ENTRIES = 2047`, `CRCC37D_FLIP_THRESHOLD = MAX-30`, packed `crcc37d_notifier`/`crcc37d_entry` layouts, and declarations for shared context helpers. Integration role: used by `crcc37d.c`, `crcc57d.c`, and `crcca7d.c`. Risk/study note: structure packing and reserved fields are hardware-facing and must stay exact.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcc57d.c`
- Purpose: `c57d` CRC source programming variant while reusing `c37d` notifier layout and context parsing.
- Key details: `crcc57d_set_src()` supports only SOR and SF primary sources in visible code; the exported `crcc57d` table reuses `crcc37d_set_ctx`, `crcc37d_get_entry`, and `crcc37d_ctx_finished`. Study note: PIOR/DAC/RG are absent here, reflecting narrower hardware routing in this backend.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/crcca7d.c`
- Purpose: Blackwell CRC backend using physical notifier addresses instead of DMA objects.
- Important symbols: `crcca7d_set_ctx()` writes `HEAD_SET_SURFACE_ADDRESS_{HI,LO}_CRC`; `crcca7d_set_src()` disables by clearing control plus address, or enables by setting source then control fields. Integration role: exported as `crcca7d` and reuses `crcc37d` entry parsing/status logic with the same notifier layout. Risk/study note: `primary_crc` is only assigned for SOR/SF cases; other nonzero source types are unsupported in visible code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs.c`
- Purpose: top-level cursor channel constructor dispatch by hardware class.
- Important symbols: ordered `curses[]` maps class constants to `curs507a_new`, `curs907a_new`, or `cursc37a_new`; `nvif_mclass()` probes the supported cursor-immediate channel class. Integration role: called from head creation to build one cursor plane per head. Study note: error is explicit if no cursor class matches.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs.h`
- Purpose: cursor-window constructor declarations and shared `curs507a_new_()` helper prototype.
- Key details: separates generic helper from generation wrappers, with final public entry `nv50_curs_new()`. Integration role: included by head code and per-generation cursor files. Study note: immediate-window behavior is abstracted through `nv50_wimm_func` from `wndw.h`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs507a.c`
- Purpose: baseline cursor immediate channel implementation: plane validation, hotspot updates, interlocked cursor updates, and user object construction.
- Important symbols/config: `curs507a_space()` polls `FREE.COUNT`; `curs507a_update()` emits `UPDATE` with core interlock disabled; `curs507a_acquire()` enforces square cursor, packed pitch, no source offsets, and delegates layout/format checks to `head->func`; `curs507a_prepare()` forces a core lock when cursor backing handle/offset changes. Integration role: shared constructor backbone for later cursor classes. Risk/study note: cursor scanout address is tracked in head state, not pushed directly here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs907a.c`
- Purpose: `907a` cursor wrapper over the `507a` implementation with a different per-head interlock bit encoding.
- Key details: `interlock_data` uses `0x00000001 << (head * 4)` instead of the older `* 8`. Study note: functionality is otherwise inherited entirely from `curs507a`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/cursc37a.c`
- Purpose: Volta-style cursor immediate channel methods with `c37a` register programming.
- Important symbols: `cursc37a_update()` writes `NVC37A.UPDATE = 1`; `cursc37a_point()` uses indexed `SET_CURSOR_HOT_SPOT_POINT_OUT(0)`; constructor still delegates to `curs507a_new_()` for plane creation/object setup. Risk/study note: only the immediate programming ops change; acquisition/validation logic still comes from `curs507a`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/dac507d.c`
- Purpose: DAC output control helper for older core classes.
- Key details: `dac507d_ctrl()` optionally derives HSYNC/VSYNC polarity from `nv50_head_atom`, then pushes `DAC_SET_CONTROL` and `DAC_SET_POLARITY`. Integration role: exported as `dac507d` in `nv50_outp_func` and used by older core tables. Study note: polarity programming is absent from later `dac907d`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/dac907d.c`
- Purpose: simplified DAC control helper for `907d`-era hardware.
- Key details: `dac907d_ctrl()` only emits `DAC_SET_CONTROL`, no separate polarity method. Integration role: paired with `core907d`/`core917d`. Risk/study note: polarity handling likely moved into other head/output resource registers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/disp.c`
- Purpose: central NV50+ display engine implementation: EVO channel allocation, DMA push-buffer management, encoder/connector/head creation, HDMI/audio/DP/MST behavior, atomic check/commit, runtime init/fini, and format modifier exposure.
- Important symbols/config: `nv50_dmac_create()` chooses VRAM pushbuffers on Pascal or via module param `kms_vram_pushbuf`; `nv50_disp_atomic_commit_tail()` sequences disable/flush/set/update across heads, planes, MST payloads, CRC contexts, and vblank events; `nv50_display_create()` allocates shared sync BO, core channel, outputs, CRTCs, cursor size limits, and format modifiers (`disp50xx_modifiers`, `disp90xx_modifiers`, `wndwc57e_modifiers`, `wndwca7e_modifiers`). Dependencies are broad: DRM atomic/MST/EDID/HDMI/audio helpers, NVIF/NVHW classes, nouveau connector/output helpers, PM runtime, and many local backends. Risk/study note: this file contains the highest integration complexity; key fragile areas are push-buffer wrapping, flush ordering, MST payload transitions, and the split between core-locked vs non-core window updates.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/disp.h`
- Purpose: display-engine shared types and constants.
- Key details: `struct nv50_disp` holds the NVIF display object, core backend, caps object, shared sync BO, and global display mutex; macros carve the sync BO into notifier/semaphore slots (`NV50_DISP_CORE_NTFY`, `NV50_DISP_WNDW_*`, etc.); `struct nv50_dmac` and `struct nv50_outp_atom` describe DMA channels and per-commit encoder changes. Integration role: foundational header for core/head/window/CRC/atomic code. Study note: interlock typing (`NV50_DISP_INTERLOCK_*`) is central to commit ordering.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/handles.h`
- Purpose: documents and defines nouveau’s hard-coded object handles for display-related NVIF objects.
- Important symbols: `NV50_DISP_HANDLE_SYNCBUF`, `NV50_DISP_HANDLE_VRAM`, `NV50_DISP_HANDLE_WNDW_CTX(kind)`, and `NV50_DISP_HANDLE_CRC_CTX(head, i)`. Integration role: used when constructing CTXDMAs and CRC notifier objects. Risk/study note: uniqueness, not numeric meaning, is the stated invariant.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head.c`
- Purpose: generic CRTC/head orchestration: atomic validation, state duplication/reset, flush helpers, vblank/CRC hookup, and head object creation with base/overlay/cursor planes.
- Important symbols: `nv50_head_flush_clr/set/set_wndw()` dispatch through `nv50_head_func`; `nv50_head_atomic_check()` computes mode/view/dither/procamp/LUT/core/cursor changes and sets `lock_core`; `nv50_head_create()` chooses legacy or newer plane model based on display class, creates window planes, enables color management, allocates LUT storage, and binds a vblank event. Dependencies: CRC subsystem, LUT subsystem, connector properties, DRM atomic helpers, `disp->core->func->head`. Risk/study note: this is the state-reduction layer where connector/head/window state converge before hardware-specific push methods run.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head.h`
- Purpose: head/CRTC interface definitions and declarations for all generation-specific head backends.
- Key details: `struct nv50_head` embeds `nouveau_crtc`, CRC runtime state, OLUT storage, and optional MST encoder; `struct nv50_head_func` defines the per-generation head programming API, including view/mode/LUT/core/cursor/base/ovly/or/display_id/static window mapping. Integration role: shared contract between generic head logic and hardware-specific register emitters. Study note: backend differences are concentrated here and in `core_func.head`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head507d.c`
- Purpose: baseline head programming for older EVO classes: mode timing, viewport, base/overlay usage bounds, core surface, cursor, OLUT, dither, and procamp.
- Important symbols/config: `head507d_core_calc()` synthesizes a dummy/core surface whenever base, overlay, or cursor need one; `head507d_olut()` only accepts 256-entry LUTs and chooses LORES vs HIRES by base cpp; `head507d_mode()` translates DRM mode timing into hardware raster fields. Dependencies: `push507c`, `cl507d`, shared `disp->core->chan`. Risk/study note: there is a suspicious duplicated `NVVAL(..., PITCH, ...)` use in `HEAD_SET_STORAGE`; visible code suggests packed bitfield construction is delicate.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head827d.c`
- Purpose: `827d` head variant reusing most `507d` logic but switching cursor/core/LUT context-DMA programming to `827d` registers.
- Key details: `head827d_curs_set/clr()`, `head827d_core_set()`, and `head827d_olut_set/clr()` add explicit context DMA object binding. Integration role: extends older functional model to hardware that separates object handles more explicitly. Study note: mode/view/base/ovly/dither/procamp remain inherited unchanged.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head907d.c`
- Purpose: `907d` head backend for newer hardware with output-resource control, larger LUT support, explicit pixel clock registers, and updated base/overlay/cursor/core methods.
- Important symbols: `head907d_or()` programs CRC raster mode, sync polarities, and pixel depth; `head907d_olut()` accepts 256 or 1024 entries and uses interpolated unity-range modes; `head907d_mode()` switches to frequency-in-Hz clock programming. Integration role: base for `head917d` and later CRC-enabled heads. Risk/study note: the hardcoded control word `0x31ec6000 | head->base.index << 25` in `HEAD_SET_CONTROL` is opaque and hardware-specific.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/head917d.c`
- Purpose: `917d` refinement over `907d`, mainly extending cursor size support and base-channel usage flags.
- Key details: `head917d_curs_layout()` accepts 32/64/128/256 cursor sizes based on framebuffer width; `head917d_base()` adds `BASE_LUT = USAGE_1025`; `head917d_dither()` uses `NV917D` registers. Integration role: generation-specific delta layer while reusing most `907d` methods. Study note: visible differences track Maxwell/Pascal cursor/LUT capabilities.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/headc37d.c`
- Purpose: Volta-era head backend with new cursor composition path, output LUT programming model, static window mapping, and simplified viewport programming.
- Important symbols/config: `headc37d_or()` remaps `asyh->or.depth` through a hacky compatibility switch; `headc37d_olut()` uses `HEAD_SET_CONTROL_OUTPUT_LUT` with 257/1025 sizing; `headc37d_mode()` directly pokes undocumented offsets via `PUSH_NVSQ` for interlace/blank2 and sets head usage bounds inline; `headc37d_static_wndw_map()` assigns two windows per head. Risk/study note: several `XXX` comments and raw offsets indicate incomplete documentation and likely fragile hardware knowledge.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/headc57d.c`
- Purpose: Turing/Ampere-style head backend with display-id support, revised OLUT storage format, and updated output-resource/procamp handling.
- Important symbols: `headc57d_display_id()` writes a raw register via `PUSH_NVSQ`; `headc57d_olut()` always configures direct10 + interpolation with a VSS header and custom loaders for 256-entry vs full-resolution LUTs; `headc57d_mode()` sets head usage bounds with `OLUT_ALLOWED`/scaler taps. Integration role: paired with `corec57d` and MST/display-id paths in `disp.c`. Risk/study note: raw register writes and the custom VSS-packed LUT format are the main ABI-sensitive areas.
