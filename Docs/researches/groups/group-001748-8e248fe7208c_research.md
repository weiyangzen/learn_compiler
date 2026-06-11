## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/priv.h`
**Purpose:** Private fault-subdevice interface and per-buffer state shared by implementation files. **Key symbols/config:** `struct nvkm_fault_buffer` embeds `nvkm_object`, buffer MMIO state (`entries`, `get`, `put`), backing memory, GPU address, and interrupt handle; `struct nvkm_fault_func` is the generation hook table for subdev lifecycle, buffer ops, and user exposure. **Dependencies/integration:** Pulls in fault core API plus event/object infrastructure; exposes GP100/GV100/TU102-adjacent helpers and `nvkm_ufault_new()` for user objects. **Risks/study notes:** Buffer behavior is heavily callback-driven, so tracing the active `nvkm_fault_func` instance is the main way to understand runtime behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/tu102.c`
**Purpose:** TU102-specific fault subdevice backend. **Key symbols/config:** `tu102_fault_buffer_notify()` converts per-buffer interrupts into `NVKM_FAULT_BUFFER_EVENT_PENDING`; `tu102_fault_info_fault()` decodes MMIO registers `0xb83080`..`0xb83094` into `nvkm_fault_data` and forwards to `nvkm_fifo_fault()`. **Dependencies/integration:** Builds on generic fault allocation via `nvkm_fault_new_()`, GV100 worker processing, GP100 buffer pinning, device virtual-function interrupt routing, and blocks devices managed by GSP RM via `nvkm_gsp_rm()`. **Risks/study notes:** This file is register-map heavy and assumes hardcoded buffer layout/interrupt selectors from `0x100ee0/0x100ee4`; init/fini ordering matters because workqueue notifications and inth handlers are explicitly blocked/flushed.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fault/user.c`
**Purpose:** Exposes a fault buffer as a user-visible `nvkm_object`. **Key symbols/config:** `nvkm_ufault_map()` maps the buffer through BAR2 using `resource_addr(..., NVKM_BAR2_INST) + buffer->addr`; `nvkm_ufault_uevent()` wires userspace event subscriptions to `buffer->fault->event`; `nvkm_ufault_new()` publishes `entries/get/put` through `nvif_clb069_v0`. **Dependencies/integration:** Uses object/event/memory helpers, the private fault buffer object, and `nvif_unpack()` ABI parsing. **Risks/study notes:** No ownership transfer occurs in dtor; object lifetime is tied to the underlying shared `nvkm_fault_buffer`, so state consistency depends on higher-level fault subdevice lifetime.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/Kbuild`
**Purpose:** Build manifest for the FB/RAM subdev implementation set. **Key symbols/config:** Adds generation-specific FB backends (`nv04` through `gb202`), the RM/GSP wrapper `r535.o`, shared RAM manager code, and memory-type calculators (`sddr2`, `sddr3`, `gddr3`, `gddr5`) into `nvkm-y`. **Dependencies/integration:** This is the compilation switchboard that decides which source files participate in the Nouveau NVKM FB subsystem. **Risks/study notes:** Manifest order mirrors architecture layering and is a useful map for studying family evolution.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/base.c`
**Purpose:** Core FB-subdevice lifecycle and shared services. **Key symbols/config:** Implements tile wrapper calls, BIOS RAM-type detection via `nvbios_M0203Em()`, compression-tag allocator setup in `nvkm_fb_oneinit()`, VPR unlock flow in `nvkm_fb_mem_unlock()`, and constructor/destructor plumbing including DMA-mapped sysmem flush pages. **Dependencies/integration:** Centralizes calls into `nvkm_fb_func` hooks, RAM objects, MM allocators, BIOS parsers, GR/MPEG retile notifications, falcon firmware cleanup, and device options like `NvFbBigPage`. **Risks/study notes:** Cleanup paths are subtle because tile state, MM allocators, RAM instances, firmware, and DMA mappings must all stay paired; unsupported `vidmem.size` falls through to `WARN_ON(1)`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/g84.c`
**Purpose:** Minimal G84 FB backend selection. **Key symbols/config:** `g84_fb` reuses `nv50` infrastructure with `nv50_ram_new`, `nv20_fb_tags`, and a G84-specific trap mask `0x001d07ff`. **Dependencies/integration:** Instantiated through `nv50_fb_new_()`. **Risks/study notes:** Behavior is almost entirely inherited, so debugging requires following `nv50` generic FB code and the chosen RAM backend.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ga100.c`
**Purpose:** GA100 FB backend definition with optional GSP/RM path. **Key symbols/config:** Reuses GF100/GM200/GV100/GP100 helpers, sets `gp102_ram_new`, `gp102_fb_vidmem_size`, and `default_bigpage = 16`. **Dependencies/integration:** Chooses `r535_fb_new()` when `nvkm_gsp_rm(device->gsp)` is active, otherwise `gf100_fb_new_()`. **Risks/study notes:** Functional split between native and GSP-managed paths is the main integration boundary to study.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ga102.c`
**Purpose:** GA102 FB backend with VPR scrubber support. **Key symbols/config:** `ga102_fb_vidmem_size()` reads VRAM size from `0x1183a4 << 20`; `ga102_fb_oneinit()` constructs a HS-v2 falcon firmware object named `"mem-unlock"` under `nvdec/scrubber`; firmware blobs are declared with `MODULE_FIRMWARE`. **Dependencies/integration:** Reuses GM200/GV100/GP100/GP102 logic and falls back to `r535_fb_new()` under GSP RM. **Risks/study notes:** Scrubber availability is firmware-dependent, and the oneinit path assumes `device->nvdec[0]` exists.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gb100.c`
**Purpose:** GB100-era FB wrapper for RM/GSP-managed hardware. **Key symbols/config:** `gb100_fb_sysmem_flush_page_init()` programs HSHUB PCIe flush sysmem address registers for both regular and EG paths after checking a 52-bit DMA limit; `vidmem.size` is inherited from `ga102_fb_vidmem_size`. **Dependencies/integration:** Uses hardware header constants from `dev_hshub_base.h` and always constructs through `r535_fb_new()`. **Risks/study notes:** Only a narrow subset of FB behavior is implemented here; most functionality must come from RM/GSP or common core code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gb202.c`
**Purpose:** GB202-specific sysmem flush-page programming. **Key symbols/config:** Writes `flush_page_addr` into `NV_PFB_FBHUB0_PCIE_FLUSH_SYSMEM_ADDR_{HI,LO}` with a 52-bit DMA limit check. **Dependencies/integration:** Like GB100, uses `r535_fb_new()` and inherits VRAM-size logic from `ga102_fb_vidmem_size`. **Risks/study notes:** Extremely thin wrapper; correctness depends on the referenced register definitions and RM path.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gddr3.c`
**Purpose:** Helper for translating BIOS timing fields into GDDR3 mode-register values. **Key symbols/config:** Translation tables `ramgddr3_cl_lo/hi` and `ramgddr3_wr_lo`; `nvkm_gddr3_calc()` derives `CL/CWL/WR/DLL/ODT/RON` from BIOS versions `0x10` or `0x20` and rewrites `ram->mr[0..1]`. **Dependencies/integration:** Called by RAM reclocking code after BIOS parsing fills `ram->next->bios` and existing MR state. **Risks/study notes:** Unsupported timing encodings return `-EINVAL/-ENOSYS`; comments note incomplete vendor documentation and possible ambiguity in overlap cases.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gddr5.c`
**Purpose:** Helper for computing GDDR5 mode-register programming. **Key symbols/config:** `nvkm_gddr5_calc()` consumes BIOS `ramcfg_ver == 0x11` and `timing_ver == 0x20`, rewrites MR0/MR1/MR3/MR5/MR6/MR7/MR8, and tracks `mr1_nuts` for mixed-partition hardware behavior. **Dependencies/integration:** Used by GK104-family RAM transition scripts. **Risks/study notes:** The `NOTE00()` macro forces a branch the authors themselves call uncertain; several comments document “matches binary driver for now” rather than fully understood semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gf100.c`
**Purpose:** Base FB backend for Fermi-style hardware. **Key symbols/config:** `gf100_fb_oneinit()` allocates MMU debug buffers in instmem, sized via `NvFbBigPage` and `MmuDebugBufferSize`; `gf100_fb_init_page()` toggles bigpage mode at `0x100c80`; `gf100_fb_sysmem_flush_page_init()` programs a 40-bit flush address into `0x100c10`. **Dependencies/integration:** Supplies the shared `gf100_fb` function table used by many later generations and hooks into thermal clock-gating setup. **Risks/study notes:** Constructor ignores the return value of `nvkm_fb_ctor()` in `gf100_fb_new_()`, so failure handling depends on assumptions elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gf100.h`
**Purpose:** Header for the GF100 FB wrapper type and exported helpers. **Key symbols/config:** Defines `struct gf100_fb { struct nvkm_fb base; }`, `gf100_fb()` cast helper, and prototypes for common init/dtor/intr logic plus `gm200_fb_init()`. **Dependencies/integration:** Bridges generation-specific source files to the generic private FB API. **Risks/study notes:** Header guard name still references `RAM_NVC0`, reflecting historical renaming rather than current module scope.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gf108.c`
**Purpose:** GF108 backend variant. **Key symbols/config:** Reuses GF100 logic but swaps in `gf108_ram_new`; bigpage default remains 17 and sysmem flush/init/intr paths are inherited unchanged. **Dependencies/integration:** Constructed by `gf100_fb_new_()`. **Risks/study notes:** Nearly all behavioral differences live in the RAM backend, not the FB wrapper.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gh100.c`
**Purpose:** GH100 sysmem-flush-page wrapper for RM/GSP-backed hardware. **Key symbols/config:** Shifts `flush_page_addr` by `NV_PFB_NISO_FLUSH_SYSMEM_ADDR_SHIFT` before programming `NV_PFB_FBHUB_PCIE_FLUSH_SYSMEM_ADDR_{HI,LO}`; checks a 52-bit DMA limit. **Dependencies/integration:** Uses GH100 register headers and always routes through `r535_fb_new()`. **Risks/study notes:** Address shift makes this variant semantically different from GB202/GB100; that hardware-specific encoding is the key thing to preserve.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gk104.c`
**Purpose:** GK104 FB wrapper plus clock-gating register tables. **Key symbols/config:** Exports four `nvkm_therm_clkgate_init` arrays grouped into `gk104_fb_clkgate_pack`, then builds an FB func table that reuses GF100 mechanics with `gk104_ram_new`. **Dependencies/integration:** `gf100_fb_init()` consumes `clkgate_pack` via the thermal subdev. **Risks/study notes:** The file mainly defines static register programming data; correctness depends on packing the right arrays in the right order.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gk104.h`
**Purpose:** Public declarations for the GK104 clock-gating tables. **Key symbols/config:** Declares the four exported `gk104_fb_clkgate_*` arrays. **Dependencies/integration:** Used by `gk110.c` to reuse shared table fragments. **Risks/study notes:** This header only exposes data, not behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gk110.c`
**Purpose:** GK110 FB variant with a slightly different BLCG setup. **Key symbols/config:** Defines `gk110_fb_clkgate_blcg_init_unk_0[]`, then reuses GK104 VM/main/broadcast packs in `gk110_fb_clkgate_pack`; all functional hooks remain GF100-style with `gk104_ram_new`. **Dependencies/integration:** Constructed by `gf100_fb_new_()`. **Risks/study notes:** The only visible architectural delta here is clock-gating register programming.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gk20a.c`
**Purpose:** GK20A integrated-GPU FB wrapper. **Key symbols/config:** Comment explicitly notes it is GF100-like “without the ability to allocate VRAM”; accordingly there is no `ram_new` hook or flush-page setup. **Dependencies/integration:** Still uses `gf100_fb_new_()` for common lifecycle. **Risks/study notes:** Missing VRAM allocator is the primary behavioral distinction to remember.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gm107.c`
**Purpose:** GM107 FB variant. **Key symbols/config:** Reuses GF100 hooks and selects `gm107_ram_new`; default bigpage stays 17. **Dependencies/integration:** Simple constructor wrapper around `gf100_fb_new_()`. **Risks/study notes:** Actual generation differences are pushed into the RAM implementation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gm200.c`
**Purpose:** GM200 FB backend with new page-control semantics and MMU debug buffer programming. **Key symbols/config:** `gm200_fb_init_page()` adds a per-instance `page == 0` mode and writes different bitfields into `0x100c80`; `gm200_fb_init()` publishes `mmu_wr/mmu_rd` addresses and buffer-size encoding into `0x100cc8/0x100ccc/0x100cc4`. **Dependencies/integration:** Reuses GF100 oneinit/intr and `gm200_ram_new`. **Risks/study notes:** Page-mode handling is generation-sensitive; writing wrong encodings here would affect MMU behavior globally.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gm20b.c`
**Purpose:** GM20B integrated variant of the GM200-style FB backend. **Key symbols/config:** Uses `gm200_fb_init` and `gm200_fb_init_page`, but omits any `ram_new` hook because VRAM allocation is not supported. **Dependencies/integration:** Still constructed through `gf100_fb_new_()`. **Risks/study notes:** Like GK20A, the absence of dedicated RAM management is the important difference.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gp100.c`
**Purpose:** GP100 FB backend. **Key symbols/config:** `gp100_fb_init_unkn()` mirrors selected FB/MMU registers into `0x1fac80`..`0x1faccc`; `gp100_fb_init_remapper()` disables the address remapper via `0x100c14`; RAM is handled by `gp100_ram_new`. **Dependencies/integration:** Builds on GM200/GF100 shared logic. **Risks/study notes:** The mirrored-register block is undocumented in this file; its role is a study point when comparing Pascal bring-up.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gp102.c`
**Purpose:** GP102 FB backend with native vidmem sizing and VPR scrub support. **Key symbols/config:** `gp102_fb_vidmem_size()` decodes size from `0x100ce0` with a special 15/16 reduction flag; `gp102_fb_oneinit()` creates an NVDEC scrubber firmware object; `gp102_fb_vpr_scrub_required()` probes `0x100cd0`. **Dependencies/integration:** Reuses GM200 page/init, GP100 remapper, GF100 ctor, and declares per-chip scrubber firmware blobs. **Risks/study notes:** Size decode and VPR unlock are register- and firmware-dependent; both are likely failure hotspots on unsupported boards.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gp10b.c`
**Purpose:** GP10B FB wrapper. **Key symbols/config:** Uses GM200 init/page logic and GF100 interrupt/flush setup, but provides no RAM backend or special hooks. **Dependencies/integration:** Constructed by `gf100_fb_new_()`. **Risks/study notes:** Another integrated/simple variant whose meaning is mostly in what it omits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gt215.c`
**Purpose:** GT215 FB wrapper atop the NV50 FB framework. **Key symbols/config:** Selects `gt215_ram_new`, `nv20_fb_tags`, and a trap mask `0x000d0fff`. **Dependencies/integration:** Uses `nv50_fb_new_()` and thus the NV50 trap-decoding/intr pipeline. **Risks/study notes:** Most complexity is in the GT215 RAM reclocking backend, not this wrapper.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/gv100.c`
**Purpose:** GV100 FB variant. **Key symbols/config:** Restricts bigpage mode to `page == 16` in `gv100_fb_init_page()`, inherits GP102 VPR/vidmem handling and GP100 “unkn” register mirroring, and sets `default_bigpage = 16`. **Dependencies/integration:** Uses `gp102_ram_new` with `gf100_fb_new_()`. **Risks/study notes:** The explicit rejection of other page sizes is the most visible behavioral constraint.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/mcp77.c`
**Purpose:** MCP77 FB wrapper. **Key symbols/config:** Uses `mcp77_ram_new` and trap mask `0x001d07ff`, with no explicit tag allocator. **Dependencies/integration:** Reuses NV50 FB infrastructure. **Risks/study notes:** Stolen-memory handling lives in the RAM backend.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/mcp89.c`
**Purpose:** MCP89 FB wrapper. **Key symbols/config:** Shares `mcp77_ram_new` but changes the trap mask to `0x089d1fff`. **Dependencies/integration:** Built on `nv50_fb_new_()`. **Risks/study notes:** Different trap mask implies different VM fault decode setup even though RAM handling is shared.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv04.c`
**Purpose:** Earliest visible FB backend initialization. **Key symbols/config:** `nv04_fb_init()` writes `NV04_PFB_CFG0` to `0x1114` based on historical DDX behavior, while `ram_new` uses `nv04_ram_new`. **Dependencies/integration:** Pure generic `nvkm_fb_new_()` construction with minimal hooks. **Risks/study notes:** Comment explicitly says MMIO traces disagree somewhat with the chosen writeback pattern.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv10.c`
**Purpose:** NV10 tiled-memory support. **Key symbols/config:** `nv10_fb_tile_init/fini/prog()` manage 8 tile regions and program registers `0x100240`..`0x100248`; tile state is simple address/limit/pitch with no compression tags. **Dependencies/integration:** Used directly by `nv10_fb` and reused by `nv1a_fb`. **Risks/study notes:** Tile programming relies on a readback after MMIO write, suggesting ordering sensitivity.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv1a.c`
**Purpose:** NV1A FB backend variant. **Key symbols/config:** Reuses the NV10 tile hooks and swaps in `nv1a_ram_new`. **Dependencies/integration:** Generic `nvkm_fb_new_()` wrapper. **Risks/study notes:** The only visible difference from NV10 here is RAM sourcing.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv20.c`
**Purpose:** NV20 FB backend adding compression-tagged tiled surfaces. **Key symbols/config:** `nv20_fb_tile_comp()` allocates comptag MM nodes and encodes Z16 vs Z24S8 formats into `tile->zcomp`; `nv20_fb_tags()` reads available tags from `0x100320`; programming writes an extra Z-compression register at `0x100300`. **Dependencies/integration:** Uses `fb->ram->parts` and the shared `fb->tags.mm` allocator created in base code. **Risks/study notes:** Tile allocation couples surface size, RAM partition count, and compression mode, so debugging rendering faults often starts here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv25.c`
**Purpose:** NV25-specific variation of NV20 compression encoding. **Key symbols/config:** Only `nv25_fb_tile_comp()` differs, changing the Z-compression bit layout while reusing all other NV20 hooks. **Dependencies/integration:** Shares `nv20_fb_tags`, tile init/fini/prog, and `nv20_ram_new`. **Risks/study notes:** Small code delta, but hardware-specific bitfield changes make copy/paste mistakes easy.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv30.c`
**Purpose:** NV30 FB backend with more complex tile/compression programming and memory-timing init. **Key symbols/config:** `nv30_fb_tile_init()` chooses alternate bank offsets for zeta surfaces; `nv30_fb_tile_comp()` changes Z-compression packing; `nv30_fb_init()` computes timing reference registers through `calc_bias()`/`calc_ref()` for certain chipsets. **Dependencies/integration:** Extends NV20-style tag allocation and generic FB lifecycle. **Risks/study notes:** Timing init contains chipset-specific conditionals and magic constants; that part is harder to validate than the tile code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv35.c`
**Purpose:** NV35 compression variant. **Key symbols/config:** `nv35_fb_tile_comp()` changes Z-compression format bits and range packing while reusing NV30 init/tile logic. **Dependencies/integration:** Shares NV20 tag allocator and NV30 tile init. **Risks/study notes:** Another mostly-bitfield-only delta.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv36.c`
**Purpose:** NV36 compression variant. **Key symbols/config:** `nv36_fb_tile_comp()` selects yet another Z-compression encoding and high-bit packing. **Dependencies/integration:** Reuses NV30 init and most shared tile helpers. **Risks/study notes:** Same architectural pattern as NV35: tiny code surface, hardware-specific bit semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv40.c`
**Purpose:** NV40 FB backend with revised z-compression and an init-time MMIO toggle. **Key symbols/config:** `nv40_fb_tile_comp()` only enables split-grad Z24S8 compression when `flags & 2`; `nv40_fb_init()` clears bit `0x00008000` at `0x10033c`. **Dependencies/integration:** Uses `nv40_ram_new` and shared NV30/NV20 tile pieces. **Risks/study notes:** Compression is conditional on format, unlike earlier variants.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv41.c`
**Purpose:** NV41 FB backend with different tile register locations and 12 tile regions. **Key symbols/config:** `nv41_fb_tile_prog()` writes `0x100600`..`0x100700`; `nv41_fb_init()` writes `0x100800 = 1`. **Dependencies/integration:** Reuses `nv40_fb_tile_comp` and `nv41_ram_new`. **Risks/study notes:** Register-bank relocation is the main difference from NV40.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv44.c`
**Purpose:** NV44 FB backend for simpler VRAM-mode tiles. **Key symbols/config:** `nv44_fb_tile_init()` drops alternate bank handling and sets “mode = vram”; `nv44_fb_init()` writes `0x100850` and `0x100800`. **Dependencies/integration:** Uses `nv44_ram_new` and 12 tile regions. **Risks/study notes:** No compression hook is present, so tile behavior is materially simpler.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv46.c`
**Purpose:** NV46 tile-layout variant. **Key symbols/config:** `nv46_fb_tile_init()` restores a zeta-vs-non-zeta bank selector using bit 3 and raises tile-region count to 15; it reuses `nv44_fb_init/prog`. **Dependencies/integration:** Backed by `nv44_ram_new`. **Risks/study notes:** Another narrow hardware adaptation focused on tile address encoding.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv47.c`
**Purpose:** NV47 backend combining NV41-style registers with NV40-style compression. **Key symbols/config:** 15 tile regions, `nv40_fb_tile_comp`, `nv41_fb_tile_prog`, `nv41_fb_init`, and `nv41_ram_new`. **Dependencies/integration:** Generic FB constructor with mixed reused helpers. **Risks/study notes:** Good example of how this subtree composes behavior from older generation fragments.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv49.c`
**Purpose:** NV49 backend similar to NV47 but with a different RAM probe path. **Key symbols/config:** Keeps NV47 tile/compression/init behavior, swaps `nv49_ram_new`. **Dependencies/integration:** Same mixed-helper composition pattern. **Risks/study notes:** RAM detection is the meaningful differentiator here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv4e.c`
**Purpose:** NV4E backend mirroring NV44-style init/programming with NV46 tile addressing. **Key symbols/config:** 12 tile regions, `nv46_fb_tile_init`, `nv44_fb_tile_prog/init`, `nv44_ram_new`. **Dependencies/integration:** Generic constructor. **Risks/study notes:** Another hybrid configuration built from existing tile helpers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv50.c`
**Purpose:** Shared NV50-era FB framework including VM fault decoding. **Key symbols/config:** `nv50_fb_intr()` reads a six-word trap record via `0x100c90/0x100c94`, decodes engine/client/subclient/reason enums, resolves a channel by inst address, and logs a human-readable fault; `nv50_fb_init()` seeds the trap decoder with `fb->func->trap`; `nv50_fb_sysmem_flush_page_init()` programs `0x100c08`. **Dependencies/integration:** Wraps generation-specific `nv50_fb_func` objects, RAM constructors, client/channel lookup, and enum helpers. **Risks/study notes:** Fault decode paths are chipset-conditional and table-driven; wrong trap masks or enum assumptions will degrade diagnostics rather than crash immediately.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/nv50.h`
**Purpose:** Header for the NV50 FB wrapper abstraction. **Key symbols/config:** `struct nv50_fb` stores a generation-specific `nv50_fb_func *` plus `nvkm_fb base`; `nv50_fb_func` defines `ram_new`, optional `tags`, and `trap`. **Dependencies/integration:** Lets small wrapper files specify only the per-chip deltas while the common NV50 code handles lifecycle and traps. **Risks/study notes:** Compared with later `nvkm_fb_func`, this older wrapper has a much narrower customization surface.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/priv.h`
**Purpose:** Private FB-subdev API contract. **Key symbols/config:** Declares `struct nvkm_fb_func` with lifecycle hooks, sysmem/vidmem/VPR sub-structs, tile callbacks, `ram_new`, `default_bigpage`, and optional thermal clock-gate pack; also prototypes every cross-file helper used in this directory, plus `r535_fb_new()`. **Dependencies/integration:** This header is the hub linking all FB and RAM family files. **Risks/study notes:** Understanding which fields are actually populated by a given generation is essential; many are optional.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/r535.c`
**Purpose:** RM/GSP-backed FB wrapper that synthesizes an `nvkm_fb_func` at runtime. **Key symbols/config:** `r535_fb_ram_new()` builds a minimal `nvkm_ram` object from `gsp->fb.size` and `gsp->fb.region[]`, marking type as `NVKM_RAM_TYPE_UNKNOWN`; `r535_fb_new()` allocates a shallow-copy func table that only preserves dtor, sysmem flush init, vidmem size, and a replacement RAM constructor. **Dependencies/integration:** Bridges native FB lifecycle code with GSP-provided framebuffer inventory. **Risks/study notes:** Region loop repeatedly calls `nvkm_mm_init()` on the same `ram->vram`; from this snippet alone that layering deserves scrutiny.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ram.c`
**Purpose:** Generic VRAM allocation and `nvkm_memory` wrapper logic. **Key symbols/config:** `struct nvkm_vram` pairs `nvkm_memory` with an `nvkm_mm_node` chain; `nvkm_ram_get()` allocates VRAM from `ram->vram` respecting page size, contiguity, and front/back placement; `nvkm_ram_wrap()` wraps a pre-existing physical region; `nvkm_ram_ctor()` initializes type/size logging and the MM heap. **Dependencies/integration:** Used by every RAM backend and higher-level memory mapping code (`nvkm_vmm_map`, instobj wrapping). **Risks/study notes:** The dtor has two free paths depending on whether the node looks linked into MM state, so allocator provenance matters.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ram.h`
**Purpose:** Private declarations for RAM backends and MR calculators. **Key symbols/config:** Prototypes generic ctor/init/del helpers, per-generation RAM constructors, FBP/FBPA probe helpers, and memory-type-specific calculators like `nvkm_gddr3_calc()`/`nvkm_gddr5_calc()`. **Dependencies/integration:** This is the shared interface surface for all `ram*.c` files. **Risks/study notes:** Header shows the architecture clearly: probe/construct/init/calc/prog/tidy are the standard backend phases.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramfuc.h`
**Purpose:** Inline helper layer for building RAM transition scripts via `nvkm_memx`. **Key symbols/config:** `struct ramfuc` carries current `memx` program state; `struct ramfuc_reg` describes cached/strided register targets; helpers like `ramfuc_mask()`, `ramfuc_wait()`, `ramfuc_train()`, and the `ram_*` macros form the DSL used in reclocking backends. **Dependencies/integration:** Consumed heavily by GF100/GK104/GT215 RAM code. **Risks/study notes:** Sequence caching means reads may return staged values rather than hardware values within a transaction; that is intentional and important when reasoning about scripts.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgf100.c`
**Purpose:** GF100-family RAM discovery, training preparation, and memclk transition scripting. **Key symbols/config:** `gf100_ram_calc()` parses BIOS rammap/ramcfg/timing entries, computes PLL coefficients, stages a long `ramfuc` script, and branches between mode 0/1 flows; `gf100_ram_init()` loads GDDR5 training patterns; `gf100_ram_ctor()` probes FBP/LTC layout and creates one or two VRAM MM regions for mixed-memory boards. **Dependencies/integration:** Uses BIOS PLL/timing tables, clock sources, memx scripting, MM allocators, and the generic GDDR helpers. **Risks/study notes:** This file contains dense magic-register programming and several “XXX” comments; mixed-memory handling plus training state makes it one of the highest-risk pieces in the subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgf108.c`
**Purpose:** GF108 RAM backend specialization. **Key symbols/config:** `gf108_ram_probe_fbp_amount()` changes how per-FBP capacity is summed across FBPAs, then reuses GF100 init/calc/prog/tidy paths via a different `nvkm_ram_func`. **Dependencies/integration:** Constructed with `gf100_ram_new_()`. **Risks/study notes:** Only capacity probing changes, but that directly affects total VRAM and MM heap layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgk104.c`
**Purpose:** GK104-family RAM backend with extensive BIOS-driven transition logic for GDDR5 and DDR3. **Key symbols/config:** Maintains a parsed list of `nvkm_ram_data` configs, detects per-partition “nuts” differences, computes PLLs including a special hi-clock path, stages large `ramfuc` scripts in `gk104_ram_calc_gddr5()`/`gk104_ram_calc_sddr3()`, and initializes link-training data from BIOS `M0205/M0209` tables. **Dependencies/integration:** Builds on GF100 probe/ctor logic, BIOS RAM/timing/training tables, GPIO voltage controls, memx, and GDDR5/SDDR3 MR calculators. **Risks/study notes:** This is another major complexity center: transition sequencing depends on dozens of BIOS bits and per-partition overrides, and the code explicitly treats some fields as “don’t touch if invariant.”

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgm107.c`
**Purpose:** GM107 RAM backend specialization. **Key symbols/config:** Changes FBP disable probing to use register `0x021c14`, keeps `upper = 0x1000000000ULL`, and otherwise reuses GK104 init/calc/prog/tidy with `gk104_ram_dtor`. **Dependencies/integration:** Constructed via `gk104_ram_new_()`. **Risks/study notes:** Address-space sizing and disable-mask source are the only visible deltas.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgm200.c`
**Purpose:** GM200 RAM backend specialization with LTC-aware FBP sizing. **Key symbols/config:** `gm200_ram_probe_fbp_amount()` reads LTC topology from `0x022450`, `0x022458`, `0x021d38`, and `0x021d70+fbp*4`, then counts active LTCs with `hweight32()`. **Dependencies/integration:** Reuses GM107/GK104 higher-level logic. **Risks/study notes:** Mixed-memory math now depends on active LTC counts, not just FBP counts.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgp100.c`
**Purpose:** GP100 RAM backend with simpler init and different FBPA probing. **Key symbols/config:** `gp100_ram_init()` reruns RAM-map scripts using register block `0x9a065c/...`; `gp100_ram_probe_fbpa()` reads `0x90020c + fbpa*0x4000`; backend func only provides probing and init, not reclocking callbacks. **Dependencies/integration:** Uses `gf100_ram_ctor()` for VRAM sizing/MM layout. **Risks/study notes:** Compared with GK104/GF100, this backend is much thinner and appears not to support software reclocking in this subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgp102.c`
**Purpose:** GP102 RAM constructor using already-known vidmem size. **Key symbols/config:** `gp102_ram_new()` gets RAM type from BIOS memtype, size from `fb->func->vidmem.size(fb)`, constructs a minimal `nvkm_ram`, then rebuilds the VRAM MM heap excluding VGA/VBIOS reserved regions. **Dependencies/integration:** Reuses `gp100_ram_init` but not the older probe logic. **Risks/study notes:** This path assumes `vidmem.size` is accurate; if size probing is wrong, the allocator will be wrong too.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgt215.c`
**Purpose:** GT215/NVA3-era RAM reclocking and optional link training. **Key symbols/config:** `gt215_link_train_*()` manage a one-time training buffer in VRAM and compute new tap values from `ram_train_result()`; `gt215_ram_calc()` parses BIOS rammap/timing, computes PLL settings, rewrites MRs/timing registers, toggles GPIO-based voltage/ODT, and stages a large script; `gt215_ram_prog()` executes it with PFIFO/CRTC post-fixes. **Dependencies/integration:** Uses GT215 clock helpers, BIOS tables, memx scripting, GPIO, and generic DDR2/DDR3/GDDR3 MR calculators. **Risks/study notes:** The interplay of display blanking, PLL switching, self-refresh, and optional training makes this backend delicate.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/rammcp77.c`
**Purpose:** RAM backend for MCP77 integrated/stolen-memory systems. **Key symbols/config:** `mcp77_ram_new()` derives stolen-memory base/size from `0x100e10/0x100e14`, reserves an extra poller page range, and marks RAM as `NVKM_RAM_TYPE_STOLEN`; `mcp77_ram_init()` programs NISO poller addresses for several clients. **Dependencies/integration:** Uses generic RAM ctor and MM heap rebuilding. **Risks/study notes:** Reserved tail sizing includes both VBIOS and poller memory, so allocator boundaries are easy to misread.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv04.c`
**Purpose:** Oldest RAM probe path. **Key symbols/config:** Reads `NV04_PFB_BOOT_0` to infer memory size and whether memory is SGRAM or SDRAM, then constructs a plain `nvkm_ram` with `nv04_ram_func`. **Dependencies/integration:** Used by several early FB backends. **Risks/study notes:** Size decode is branchy and tied to legacy boot-register encodings.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv10.c`
**Purpose:** NV10 RAM probe path. **Key symbols/config:** Gets size from `0x10020c & 0xff000000` and type from bit 0 of `0x100200` (DDR1 vs SDRAM). **Dependencies/integration:** Reuses the inert `nv04_ram_func`. **Risks/study notes:** Straight probe-only backend with no runtime behavior beyond sizing/type.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv1a.c`
**Purpose:** NV1A integrated/stolen-memory RAM sizing. **Key symbols/config:** Locates the host bridge on bus 0, device 0:1, then reads chipset-specific PCI config words (`0x7c` or `0x84`) to derive stolen memory in MiB. **Dependencies/integration:** Returns `NVKM_RAM_TYPE_STOLEN` using `nv04_ram_func`. **Risks/study notes:** Probe depends on PCI topology being accessible exactly as expected.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv20.c`
**Purpose:** NV20 RAM probe path with partition count. **Key symbols/config:** Type is chosen from `0x001218` bits 8-9, size from `0x10020c`, and `(*pram)->parts` is set from `0x100200 & 3` plus one. **Dependencies/integration:** Uses `nv04_ram_func`, but the partition count later feeds comptag allocation in NV20+ FB code. **Risks/study notes:** Wrong `parts` value would distort compression-tag allocation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv40.c`
**Purpose:** NV40 RAM reclocking backend. **Key symbols/config:** `nv40_ram_calc()` parses the memory PLL from BIOS and computes `ctrl/coef`; `nv40_ram_prog()` blanks active CRTCs around vblank, puts memory into self-refresh, reprograms memory PLL registers for one or more partitions, runs a BIOS reset script from BIT table `M`, then restores display access. **Dependencies/integration:** Uses BIOS PLL/init tables, timer waits, and the `nv40_ram` private struct. **Risks/study notes:** Display-synchronized reclocking is timing-sensitive and this file coordinates several register banks manually.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv40.h`
**Purpose:** Private header for the NV40 RAM reclocking backend. **Key symbols/config:** Defines `struct nv40_ram` with cached `ctrl` and `coef` PLL programming values and declares `nv40_ram_new_()`. **Dependencies/integration:** Used by the NV40/NV41/NV44/NV49 probe wrappers. **Risks/study notes:** Small header; main interest is that later wrappers all share one reclocking implementation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv41.c`
**Purpose:** NV41 RAM probe wrapper. **Key symbols/config:** Selects RAM type from `0x100474` bits and sets `parts` from `0x100200`, then reuses `nv40_ram_new_()`. **Dependencies/integration:** Thin front-end over the NV40 reclocking backend. **Risks/study notes:** Probe logic differs from NV40 only in source register selection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv44.c`
**Purpose:** NV44 RAM probe wrapper. **Key symbols/config:** Same type selection from `0x100474` as NV41, but does not set `parts` after `nv40_ram_new_()`. **Dependencies/integration:** Shares NV40 reclocking machinery. **Risks/study notes:** Missing explicit `parts` setup is notable relative to NV41/NV49.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv49.c`
**Purpose:** NV49 RAM probe wrapper. **Key symbols/config:** Type selection comes from `0x100914 & 3`, then `parts` is derived from `0x100200`. **Dependencies/integration:** Again reuses `nv40_ram_new_()`. **Risks/study notes:** Another example where the wrapper’s main job is adapting probe registers to shared reclocking code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv4e.c`
**Purpose:** NV4E RAM probe wrapper with unknown type. **Key symbols/config:** Reads size from `0x10020c` and constructs RAM as `NVKM_RAM_TYPE_UNKNOWN` using `nv04_ram_func`. **Dependencies/integration:** No reclocking logic here. **Risks/study notes:** Type ambiguity is explicit; later code cannot rely on a more precise memory kind.
