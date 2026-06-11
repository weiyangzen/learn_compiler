## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec/fuc/g98.fuc0s.h`
Embedded G98 SEC falcon firmware image: `g98_sec_data` defines DMEM layout for DMA/query/condition/cipher state plus command decode tables (`common_cmd_dtable`, `engine_cmd_dtable`, `sec_dtable`), and `g98_sec_code` is raw microcode with labeled entry points for interrupt handling, context load, DMA/dtable dispatch, query/conditional commands, cache flush, SEC mode parsing, cipher-mode prep (`sec_*_prep`), and in/out copy loops. It is consumed verbatim by `g98.c`; the main risk is that all behavior is encoded as opaque magic words and fixed offsets, so any ABI mismatch with host-side expectations is hard to validate or debug from C.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec/g98.c`
Host wrapper for the G98 SEC engine: `g98_sec_intr()` decodes dispatch errors from `0x087040/0x087044`, maps status via `g98_sec_isr_error_name`, and logs channel/method context. `g98_sec` binds the embedded firmware blobs from `g98.fuc0s.h` into `nvkm_falcon_new_()`, exposing class `G98_SEC`; integration depends on the generic falcon engine and channel objects, and risk is register/bitfield knowledge being entirely hard-coded.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/Kbuild`
Build manifest for the SEC2 engine family. It always compiles `base.o` plus generation-specific backends (`gp102`, `gp108`, `tu102`, `ga102`) and the GSP/R535 fallback backend; study it to see the supported SEC2 generations in this subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/base.c`
Generic SEC2 engine lifecycle: `nvkm_sec2_new_()` allocates the engine, loads a firmware interface (`nvkm_firmware_load`), constructs the falcon plus queue manager/command/message queues, and `nvkm_sec2_init/fini` handle falcon acquisition, start, unload command, interrupt gating, and queue teardown. Dependencies are the falcon queue stack, firmware selector, MC interrupt framework, and generation-specific `nvkm_sec2_func`; risks are timeout-heavy shutdown/start paths and correct `initmsg` state transitions being essential for queue setup.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/ga102.c`
Ampere SEC2 backend with v2 firmware protocol: `ga102_sec2_initmsg()` parses `nv_sec2_init_msg_v1` queue descriptors, `ga102_sec2_intr_vector()` routes interrupts through VFN after `ga102_flcn_select()`, and `ga102_sec2_acr_bootstrap_falcon()` sends ACR bootstrap commands through SEC2. `ga102_sec2_flcn` describes new falcon register layout/DMA ops, `ga102_sec2_fwif` selects signed image loading via ACR, and `ga102_sec2_new()` switches to `r535_sec2_new()` when GSP RM is active; main risks are split interrupt routing, address override `0x840000`, and heavy reliance on firmware ABI versions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/gp102.c`
Pascal SEC2 baseline: it provides no-firmware fallback logging, ACR bootstrap command handling, bootloader descriptor writers/patchers for two firmware formats (`loader_config_v1` and `flcn_bl_dmem_desc_v2`), init-message parsing, and the main interrupt handler `gp102_sec2_intr()`. `gp102_sec2` defines falcon register layout and queue registers, `gp102_sec2_fwif` selects firmware version `1` then `0`; risks center on firmware-version-specific DMEM descriptor formats and interrupt-time init-message parsing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/gp108.c`
Thin GP108/GV100 SEC2 variant. It reuses `gp102_sec2_load`, `gp102_sec2` behavior, and `gp102_sec2_acr_1`, but narrows firmware declarations and constructs the engine through `nvkm_sec2_new_()`; study note: this file is mostly SKU/firmware binding, not new logic.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/priv.h`
Private SEC2 declarations: defines `nvkm_sec2_func` (falcon ops, unit IDs, interrupt vector hook, interrupt handler, init-message parser), `nvkm_sec2_fwif`, and shared constructors/helpers exported across generation files. It is the ABI boundary inside the SEC2 subtree; mismatched function tables or firmware loaders would break startup.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/r535.c`
Minimal SEC2 constructor for GSP-managed/R535 paths. It skips queue manager and firmware plumbing, only builds an engine plus falcon and frees just the falcon in `r535_sec2_dtor`; integration role is to expose SEC2 as a lightweight object when firmware management lives elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/tu102.c`
Turing SEC2 backend reusing Pascal message/interrupt logic with updated queue register addresses and v2 unit IDs. `tu102_sec2_new()` overrides the PRI base to `0x840000` and falls back to `r535_sec2_new()` under GSP RM; risk is that most behavior is inherited, so correctness depends on Pascal assumptions still matching Turing firmware.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/Kbuild`
Build manifest for the software engine. It compiles common support (`base.o`, `chan.o`, `nvsw.o`) plus generation implementations (`nv04`, `nv10`, `nv50`, `gf100`).

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/base.c`
Core SW-engine dispatch layer: `nvkm_sw_mthd()` finds the FIFO channel, forwards methods to `nvkm_sw_chan_mthd()`, and moves the channel to the list head for simple MRU behavior; `nvkm_sw_oclass_get/new` expose per-channel software classes through FIFO object creation. Dependencies are FIFO channels, engine locking, and generation-specific `nvkm_sw_func`; risks are linear channel lookup and list mutation under the engine spinlock.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/chan.c`
Common software-channel object implementation. `nvkm_sw_chan_mthd()` handles generic no-op `0x0000` and page-flip event `0x0500`, then delegates to channel-specific method handlers; ctor/dtor manage event state and membership in the engine channel list. Integration is with `nvkm_event` and per-generation SW classes; risk is that event semantics are intentionally sparse and method coverage is mostly downstream-specific.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/chan.h`
Private SW-channel structure and vtable. Key ABI is `struct nvkm_sw_chan` with event support and `NVKM_SW_CHAN_EVENT_PAGE_FLIP`, plus `nvkm_sw_chan_func` hooks for destructor and method handling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/gf100.c`
Fermi+ SW-engine backend adding vblank semaphore release and a few MP register methods. `gf100_sw_chan_mthd()` programs vblank offsets/values and selected `0x419e**` MP registers, while `gf100_sw_chan_vblsem_release()` writes semaphore values after a BAR flush on vblank notifications; risk is direct register exposure with limited validation (`0x644` is range-checked, others mostly are not).

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/nv04.c`
NV04-era SW engine with one custom channel state: `atomic_t ref`. `0x0150` sets the ref count, and NVSW ioctl method `NV04_NVSW_GET_REF` returns it via `nvif_unpack`; integration is small but user-visible through the NVSW object class.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/nv10.c`
Minimal NV10 SW engine. It creates bare `nvkm_sw_chan` objects and exposes the generic `nvkm_nvsw_new` class with no extra methods or state.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/nv50.c`
NV50 SW engine introduces vblank semaphore programming. Methods set context DMA, offset, value, and arm a head-specific vblank notifier; `nv50_sw_chan_vblsem_release()` writes BAR/FIFO state and either legacy or newer semaphore registers depending on chipset `0x50`, so study the split register path and fixed `notify[4]` array size.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/nv50.h`
Private NV50 SW-channel extension. It embeds base SW channel state plus four vblank notifiers and semaphore programming fields (`ctxdma`, `offset`, `value`).

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/nvsw.c`
Generic NVSW object wrapper attached to a SW channel. It provides `uevent` hookup for page-flip notifications and optional method dispatch through `nvkm_nvsw_func`; risk is small, but object behavior is entirely determined by the per-generation function table.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/nvsw.h`
Header for the per-channel NVSW object. Important symbols are `struct nvkm_nvsw`, `struct nvkm_nvsw_func`, and constructors `nvkm_nvsw_new_()` / `nvkm_nvsw_new()`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sw/priv.h`
Private SW-engine interface. `nvkm_sw_func` defines channel construction and software-class exposure; `nvkm_sw_chan_sclass` wraps a channel-object ctor plus `nvkm_sclass` metadata.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/vic/Kbuild`
VIC engine build manifest with `base.o` commented out. In this subset the VIC engine is effectively disabled at Kbuild level.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/vp/Kbuild`
VP engine build manifest. Only `nvkm/engine/vp/g84.o` is compiled.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/vp/g84.c`
G84 VP engine definition backed by the generic Xtensa engine. `g84_vp` supplies FIFO control value `0x111`, magic register value `unkd28 = 0x9c544`, and exposes class `NV74_VP2`; `g84_vp_new()` instantiates the engine at base `0x00f000`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/xtensa.c`
Generic Xtensa-backed engine support used by VP. It enumerates classes, allocates channel GPU objects, handles interrupts/hang recovery heuristics, loads firmware named `nouveau/nv84_xuc%03x` into instmem, and programs Xtensa region registers on init. Risks are firmware-name coupling, opaque register programming, and interrupt logic that infers when to enable `FIFO_CTRL` from a narrow register pattern.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/Kbuild`
Build manifest for generic falcon support: base ops, cmd/msg queues, firmware helpers, queue manager, v1 loader/start logic, and generation-specific falcon implementations (`gm200`, `gp102`, `tu102`, `ga100`, `ga102`).

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/base.c`
Central falcon utility layer. It abstracts DMA/PIO memory access, firmware load helpers (`load_imem`, `load_dmem`, `start`, `reset`), one-time falcon capability discovery (`version`, `secret`, port counts, limits), and exclusive acquisition via `nvkm_falcon_get/put`; integration touches MC/TOP/timer code, and the main risks are strict transfer alignment rules and concurrency around falcon ownership.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/cmdq.c`
Host-side falcon command queue implementation. It manages circular-buffer space, optional rewind markers, sequence assignment, synchronous/asynchronous send semantics, and readiness gating through completions; correctness depends on firmware queue protocol constants like `NV_FALCON_CMD_UNIT_ID_REWIND`, aligned message sizes, and timely replies.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/fw.c`
Generic falcon firmware object support. It patches signatures into images, maps firmware into a VMM when needed, loads/boots falcons, and parses two secure firmware container formats (`_hs` and `_hs_v2`) into loadable memory ranges and signature metadata. This is a critical ABI layer between raw firmware blobs and runtime loaders; risks are format-version branching, pointer arithmetic into blob headers, and strict assumptions about signature placement.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/ga100.c`
Ampere-era helpers for firmware signature selection. `ga100_flcn_intr_retrigger()` pokes an interrupt retrigger register, and `ga100_flcn_fw_signature()` chooses the correct signature index based on hardware fuse-version registers indexed by `engine_id`/`ucode_id`; the risk is very hardware-specific address selection with `WARN_ON` on unknown engine classes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/ga102.c`
GA102 falcon backend adds RISC-V activity detection, DMA engine programming, reset sequencing, falcon select logic, and secure firmware load/boot flow with extra engine/ucode/signature registers. It underpins Ampere SEC2/ACR paths; study the new `addr2` register bank and the DMA-based IMEM/DMEM load path, because this is where Ampere diverges sharply from GM200 PIO loading.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/gm200.c`
GM200 falcon backend is the main pre-Ampere implementation. It provides trace PC dumping, PIO IMEM/DMEM accessors, instance binding, enable/disable/reset logic, mailbox-based firmware boot, and PIO firmware loading, including secure/non-secure IMEM split; risks are timing-sensitive resets, bind-state polling, and several hard-coded mailbox/register conventions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/gp102.c`
GP102-specific falcon additions: EMEM PIO accessors and engine reset via `0x3c0`. It extends GM200 behavior rather than replacing it, so most integration is inherited by generation-specific falcon function tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/msgq.c`
Host-side falcon message queue reader. It tracks queue positions under a spinlock, reads aligned headers/payloads from DMEM, validates message size against `MSG_BUF_SIZE`, dispatches replies by sequence ID, and provides a special init-message receive path before queue metadata is fully known; risk is that malformed firmware messages can desynchronize queue state.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/priv.h`
Tiny private header exposing `nvkm_falcon_enable()` as a null-safe wrapper over `falcon->func->enable`. It is used to keep backend code compact.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/qmgr.c`
Falcon queue-manager sequence allocator. It hands out up to `NVKM_FALCON_QMGR_SEQ_NUM` sequence IDs, tracks state/callback/completion lifecycle, and owns the bitset guarding reuse; the main constraint is the small fixed pool of 16 outstanding command sequences.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/qmgr.h`
Shared falcon queue definitions. It declares queue/message constants (`HDR_SIZE`, `QUEUE_ALIGNMENT`, `MSG_BUF_SIZE`), the sequence state machine, command/message queue structs, and logging helpers used by `cmdq.c` and `msgq.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/tu102.c`
Single-purpose Turing helper: `tu102_flcn_riscv_active()` checks a Turing-specific `addr2 + 0x240` bit. It exists so higher-level falcon users can ask whether the RISC-V side is active without hard-coding generation registers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/v1.c`
Generic v1 falcon loader/start helpers. It writes IMEM and DMEM via PIO with careful handling of non-word-aligned payload tails and IMEM tag rollover every 256B, then starts execution through either `0x130` or `0x100` depending on status bits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/Kbuild`
Build manifest for firmware-structure parsers. It compiles generic firmware header, HS/LS formats, ACR structures, and falcon bootloader descriptor dump helpers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/acr.c`
Debug dump utilities for ACR WPR/LSB/descriptor structures across multiple format revisions. No control flow beyond pretty-printing, but these helpers are heavily used while building/parsing ACR images and are valuable for understanding field meanings.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/flcn.c`
Debug dump helpers for falcon bootloader-related structures: `loader_config*` and `flcn_bl_dmem_desc*`. These are the canonical visible field maps for the bootloader descriptors written by SEC2/ACR code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/fw.c`
Parser/dumper for generic binary firmware headers and bootloader descriptors. It is used by the secure-firmware constructors and LSFW loaders to interpret raw blob layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/hs.c`
Parser/dumper for HS firmware headers and load headers, including v2 metadata/signature layout. This is one of the key sources for understanding how `fw.c` derives load offsets, signature locations, and app ranges from packaged firmware.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/nvfw/ls.c`
Parser/dumper for LS firmware descriptors and secure-bootloader signature metadata. It extracts bootloader/app sizes, overlay counts, secure bootloader markers, and per-app offsets used later by ACR LSFW builders; risk is again header-version branching.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/Kbuild`
Top-level subdevice build aggregator. It includes many subsystem Kbuild fragments; in this work item the immediately relevant paths are `acr` and `bar`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/Kbuild`
Build manifest for ACR subdevice code. It compiles the generic base/LSFW logic and per-generation ACR implementations from GM200 through GA102.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/base.c`
Core ACR orchestration. It tracks HS firmware blobs and managed LS falcons, builds or validates the WPR image, allocates WPR/VMM/instance memory, boots HS firmware, exposes falcon bootstrap services, and tears everything down on fini/dtor. This is the central integration layer tying together falcon firmware parsing, SEC2/PMU/GSP ownership, and WPR layout code; risks are large because ordering, ownership, and WPR address correctness all matter.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/ga100.c`
GA100-specific ACR helpers. `ga100_acr_wpr_check()` reads WPR bounds from Ampere registers, and `ga100_acr_hsfw_ctor()` creates HS firmware objects using the v2 secure-firmware parser.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/ga102.c`
GA102 ACR backend builds/parses v2 WPR/LSB headers, patches per-LSF bootloader descriptors, supports secure-bootloader FMC signature patching for LSFW, lays out shared sub-WPR space, and loads three HS firmware roles (`AHESASC`, `ASB`, `unload`). It depends on Ampere falcon firmware helpers and Turing-style ACR init sequencing; main risks are complex format-specific patching and secure-bootloader metadata handling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gm200.c`
GM200 ACR baseline. It defines WPR alloc/layout/build/patch/parse for v0 headers, PMU-hosted HS firmware load/unload flow, ACR descriptor setup, and default bootstrap mask for FECS/GPCCS. Study this first if you need the conceptual model before later SEC2/GSPLite variants.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gm20b.c`
Tegra GM20B ACR variant. It reuses most GM200 logic but allocates WPR inside preexisting hardware bounds, uses a different bootloader descriptor format (`flcn_bl_dmem_desc`), and sets the ucode blob base/size directly in `gm20b_acr_load_setup()`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gp102.c`
Pascal ACR backend moves bootstrap ownership to SEC2 and upgrades to v1 WPR/LSB headers plus shadow-WPR handling. It defines Pascal-specific WPR allocation/layout/build/patch, ACR descriptor setup with `shadow_mem_start_addr`, and HS firmware load/unload registration; risks are doubled WPR allocation semantics and versioned signature/header coupling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gp108.c`
GP108 ACR variant reusing Pascal WPR logic with a v2 bootloader descriptor (`flcn_bl_dmem_desc_v2`) for HS firmware loading. It is mostly a binding layer selecting the right load_bld function and firmware names.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gp10b.c`
Tegra GP10B ACR backend. It is very small: firmware declarations plus a function table selecting GM20B-style load flow and GM200-style WPR logic.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/gv100.c`
GV100 ACR backend. It reuses Pascal WPR logic and GP108-style HS firmware descriptors but changes the firmware set and unload interrupt clear behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/lsfw.c`
Loader and lifetime manager for LS falcon firmware entries inside ACR. It creates/destroys `nvkm_acr_lsfw`, loads combinations of `sig/image/desc`, derives bootloader/app sizing from LS descriptors, handles secure-bootloader metadata for v2 descriptors, and also supports alternate `bl+inst+data+sig` packing paths. This file is the bridge from on-disk firmware artifacts to WPR-ready per-falcon records; the main risk is many format variants with subtly different field conventions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/priv.h`
Private ACR interface declarations. It defines `nvkm_acr_func`, HS firmware descriptors, shared helpers for WPR operations and firmware constructors, and the internal `nvkm_acr_lsf` / `nvkm_acr_hsfw` types that connect the generic base code to per-generation backends.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/acr/tu102.c`
Turing ACR backend. It boots two HS firmware stages (`AHESASC`, then `ASB`), builds a GSPLite-owned v1 WPR image with always-lazy bootstrap, tolerates missing HS firmware via no-op loaders, and blocks creation entirely when GSP RM is active. It sits conceptually between Pascal SEC2-managed ACR and Ampere’s v2 secure-bootloader flow.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/Kbuild`
Build manifest for BAR subdevice backends. It compiles common BAR code and generation-specific implementations from NV50 through TU102-era paths.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/base.c`
Generic BAR subdevice control. It exposes BAR1/BAR2 VMM accessors and reset/init/fini helpers, centralizes flush dispatch, and wires the BAR object into the subdevice lifecycle; integration is with instmem and VMM code, especially BAR2 availability state.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/g84.c`
G84 BAR backend. It reuses NV50 BAR mapping logic but overrides flush to use register `0x070000`, guarded by the BAR spinlock and a timeout poll.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/gf100.c`
GF100 BAR backend rebuilds BAR1/BAR2 using instmem-backed VMMs rather than NV50 GPU objects. It allocates per-BAR instance memory, joins VMMs, optionally halves BAR2 via `NvBar2Halve`, and uses G84-style flushes; risk is address-space sizing and the BAR2 bootstrap path needing early VMM boot.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/gf100.h`
Private GF100 BAR data structures. `struct gf100_bar` holds per-BAR instance memory/VMM pairs and the `bar2_halve` config flag.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/gk20a.c`
GK20A BAR backend. It is a stripped GF100-style BAR1-only variant with uncached I/O mapping forced on the resulting BAR object.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/gm107.c`
GM107 BAR backend. It keeps GF100 allocation logic but overrides BAR1/BAR2 wait routines to poll `0x001710` status bits directly instead of doing double flush waits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/gm20b.c`
GM20B BAR backend is another BAR1-only GF100-derived variant. It uses GM107 BAR1 wait semantics and forces uncached I/O mapping.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/nv50.c`
NV50 BAR backend builds BAR1/BAR2 page tables out of GPU objects inside a BAR memory object, creates BAR VMMs spanning device resource sizes, and programs legacy BAR registers (`0x001704`/`0x001708`/`0x00170c`). Study notes: it is older and more object-centric than GF100, and BAR2 is explicitly enabled during one-time init.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/nv50.h`
Private NV50 BAR structure definitions. It records GPU objects for BAR memory, page-directory objects, and BAR1/BAR2 window descriptors alongside the BAR VMMs.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/priv.h`
Private BAR interface. It defines `nvkm_bar_func`, constructor/export helpers, and declares generation-specific wait/fini/flush functions shared across backends.
