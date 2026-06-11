## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/mcp79.c`
Purpose/integration: minimal MCP79 GR engine wrapper that reuses shared `nv50` generation logic and only specializes the supported object classes. Important symbols: static `mcp79_gr` `nvkm_gr_func`, `mcp79_gr_new()`, classes `NV_NULL_CLASS`, `NV50_TWOD`, `NV50_MEMORY_TO_MEMORY_FORMAT`, `NV50_COMPUTE`, `GT200_TESLA`; dependencies are `nv50_gr_init/intr/chan_new/units` from `nv50.h`. Risk/study note: almost all behavior lives in shared `nv50` code, so this file is mainly a chipset/class-map selector.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/mcp89.c`
Purpose/integration: MCP89/GT21x-style wrapper over the `nv50` GR core with a slightly different class table and TLB flush hook. Important symbols: `mcp89_gr`, `mcp89_gr_new()`, `g84_gr_tlb_flush`, classes `GT214_COMPUTE` and `GT21A_TESLA`; dependencies are the same `nv50` helpers plus `g84_gr_tlb_flush`. Risk/study note: local differences are limited to object exposure and MMU/TLB behavior, so bugs here are likely class-selection or flush-path mismatches.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv04.c`
Purpose/integration: full NV04/NV05-era PGRAPH implementation, including software-emulated object-binding methods, per-channel context save/restore, interrupt handling, and engine/class registration. Important symbols: huge `nv04_gr_ctx_regs[]` register snapshot list, `nv04_gr`/`nv04_gr_chan` structs, many `nv04_gr_mthd_*` bind/method emulators, `nv04_gr_object_bind`, `nv04_gr_load_context()`/`unload_context()`, `nv04_gr_intr()`, `nv04_gr_init()`, and the `sclass` table covering legacy 2D/3D objects. Dependencies: `priv.h`, `regs.h`, core GPU object APIs, FIFO/channel APIs, timer/instmem helpers; it also exports `nv04_gr_object` and `nv04_gr_nsource` reused by later generations. Risks/study notes: this file is register-heavy and comment-documented because hardware behavior is partially emulated in software; notable sharp edges are magic init constants, lock-protected channel tables, and a suspicious `nv04_gr_mthd_set_operation()` read from `0x700000` without adding `inst`, which is worth checking when studying correctness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv10.c`
Purpose/integration: NV10/NV17 GR engine with larger context images, saved “pipe” state, special Celsius/LMA method emulation, tile programming, context switching, and interrupts. Important symbols: `pipe_state`, `nv10_gr_ctx_regs[]`, `nv17_gr_ctx_regs[]`, `PIPE_SAVE/RESTORE`, `nv17_gr_mthd_lma_window()`/`lma_enable()`, `nv10_gr_load_dma_vtxbuf()`, `nv10_gr_load_context()`/`unload_context()`, `nv10_gr_tile()`, `nv10_gr_intr()`, `nv10_gr_init()`, and `nv10_gr_new_()`. Dependencies: `nv10.h`, `regs.h`, FIFO/channel/core GPU object APIs, FB tiling helpers, and `nv04_gr_idle()`/`nv04_gr_nsource` from older GR support. Risks/study notes: the state model is much more complex than NV04 because hidden pipeline state must be synthesized/restored; the `NV_WRITE_CTX`/`NV17_WRITE_CTX` macros only write when `offset > 0`, so array index 0 can never be initialized through them, which is a visible correctness risk.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv10.h`
Purpose/integration: small public-private header for NV10-derived GR implementations. Important symbols: prototypes for `nv10_gr_new_()`, `nv10_gr_init()`, `nv10_gr_intr()`, `nv10_gr_tile()`, `nv10_gr_chan_new()`, and inclusion of `priv.h`; this is what `nv15.c`/`nv17.c` reuse. Risk/study note: this file is glue, but its prototype set defines which NV10 logic later wrappers can share without duplicating code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv15.c`
Purpose/integration: NV15 wrapper around the shared NV10 GR implementation. Important symbols: static `nv15_gr` function table reusing `nv10_gr_init/intr/tile/chan_new`, the `sclass` table, and `nv15_gr_new()` calling `nv10_gr_new_()`; the main visible delta from `nv10.c` is class `0x0096` for Celsius. Risk/study note: this file mostly encodes ABI/class exposure, so generation-specific behavior changes are driven by class IDs rather than code changes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv17.c`
Purpose/integration: NV17 wrapper over the NV10 core with its own class table. Important symbols: `nv17_gr`, `nv17_gr_new()`, and class `0x0099`, which matches the special-case method handling in `nv10_gr_mthd()`. Risk/study note: local logic is thin; studying this file mainly means correlating the advertised classes with the NV10 shared interrupt/method-emulation path.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv20.c`
Purpose/integration: NV20-class GR engine that moves channel context into explicit instance memory plus a context table, with tile programming mirrored into RDI registers and a more modern init path. Important symbols: `nv20_gr_chan_init/fini/dtor`, `nv20_gr_chan_new()` allocating a `0x37f0` instance image and seeding many fixed offsets, `nv20_gr_tile()`, `nv20_gr_intr()`, `nv20_gr_oneinit()` allocating `ctxtab`, `nv20_gr_init()`, `nv20_gr_dtor()`, and `nv20_gr_new_()`. Dependencies: `nv20.h`, `regs.h`, FIFO/channel/core memory APIs, FB tiling, timer waits, and older `nv04_gr_idle()` plus `nv10_gr_intr_name`/`nv10_gr_nstatus`. Risks/study notes: most of the instance image is magic state programming with no symbolic field names here, so ABI understanding depends on those offsets; error returns after channel allocation also deserve scrutiny because local cleanup is minimal.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv20.h`
Purpose/integration: shared header for NV20/NV2A/NV25/NV30/NV34/NV35 style GR engines. Important symbols: `struct nv20_gr` with `ctxtab`, `struct nv20_gr_chan` with `inst`, constructors/init/intr/tile prototypes, `nv30_gr_init()` forward declaration, and `nv20_gr_chan_*` lifecycle hooks. Risk/study note: this header shows the architectural shift from ad hoc register snapshots to instance-memory-backed channel contexts.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv25.c`
Purpose/integration: NV25 wrapper that keeps the NV20 engine model but uses a different context image layout and exposes Kelvin class `0x0597`. Important symbols: `nv25_gr_chan_new()` allocating `0x3724` bytes and writing generation-specific offsets, `nv25_gr` function table, and `nv25_gr_new()`. Dependencies: shared NV20 channel lifecycle helpers and NV20 engine init/intr/tile paths. Risks/study notes: nearly all local content is hard-coded context image offsets; study it as an ABI template for this chipset family rather than algorithmic code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv2a.c`
Purpose/integration: NV2A/Xbox-style variant of the NV20 GR path with its own instance layout. Important symbols: `nv2a_gr_chan_new()` allocating `0x36b0` bytes, fixed offset initialization loops, `nv2a_gr` function table, and `nv2a_gr_new()`. Dependencies: same NV20 shared lifecycle and init/intr/tile helpers. Risks/study notes: it is almost entirely a context image recipe; the `/*XXX: check!! */` comment on the state fill range highlights that at least one block is known to be uncertain.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv30.c`
Purpose/integration: NV30-era GR variant with a larger context image and its own engine init routine. Important symbols: `nv30_gr_chan_new()` allocating `0x5f48`, `nv30_gr_init()` programming many NV30-specific debug/tiling/RAM-config registers, `nv30_gr` function table, and class exposure for `rankine` (`0x0397`) plus `kelvin` (`0x0597`). Dependencies: NV20 shared destructor/oneinit/intr/tile/channel fini path, `regs.h`, FIFO/channel/core object APIs, FB access. Risks/study notes: init is full of chipset magic values and conditional RDI programming for `0x34`; context image offsets and register constants are the main reverse-engineering surface.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv34.c`
Purpose/integration: NV34 wrapper using `nv30_gr_init()` but a different context image size/layout and class table (`0x0697` rankine). Important symbols: `nv34_gr_chan_new()` allocating `0x46dc`, `nv34_gr` function table, `nv34_gr_new()`. Dependencies: NV20/NV30 shared helpers. Risks/study note: like other wrappers, correctness hinges on the hard-coded context offset recipe matching this chipset’s expected memory image.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv35.c`
Purpose/integration: NV35 wrapper around NV30/NV20 shared GR code with another context image variant. Important symbols: `nv35_gr_chan_new()` allocating `0x577c`, `nv35_gr` function table, `nv35_gr_new()`, and rankine class `0x0497`. Dependencies: shared NV20 lifecycle and `nv30_gr_init()`. Risks/study note: almost pure data-layout specialization; any bug will likely be from wrong offsets/initial values rather than control flow.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv40.c`
Purpose/integration: major NV40 GR implementation with per-channel GPU-object contexts generated by `nv40_grctx_*`, runtime channel tracking by instance address, chipset-specific tiling/zcomp programming, interrupt decoding, and full engine init. Important symbols: `nv40_gr_units()`, `nv40_gr_object_bind`, `nv40_gr_chan_bind/fini/dtor/new`, `nv40_gr_tile()`, `nv40_gr_intr()`, `nv40_gr_init()`, `nv40_gr_new_()`, and the `sclass` table including `0x4097` curie. Dependencies: `nv40.h`, `regs.h`, FB/timer/FIFO/core GPU object helpers, and external `nv40_grctx_init/fill()`. Risks/study notes: several recovery paths are blunt or timeout-prone (`ctxprog timeout`), channel lookup mutates an LRU-style list under the engine lock, and tiling/register programming varies heavily by chipset branch.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv40.h`
Purpose/integration: header for NV40/NV44-style GR engines and channels. Important symbols: `struct nv40_gr` with `size` and channel list, `struct nv40_gr_chan` with `fifo`, `inst`, and list node, prototypes for `nv40_gr_new_()/init()/intr()/units()/chan_new()`, exported `nv40_gr_object`, `nv44_gr_class()`, and `nv40_grctx_init/fill()`. Risk/study note: `nv44_gr_class()` is a compact hardware-feature predicate based on chipset bits and is likely used elsewhere as a capability gate.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv44.c`
Purpose/integration: NV44/G7x-adjacent wrapper over the NV40 engine with a different tile programming routine and class ID `0x4497`. Important symbols: `nv44_gr_tile()`, static `nv44_gr` `nvkm_gr_func`, and `nv44_gr_new()`. Dependencies: shared `nv40_gr_init/intr/units/chan_new` and tile register macros from `regs.h`. Risks/study note: the local logic is all chipset-switch register selection, so any regression will show up as wrong tile/Z compression register programming.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv50.c`
Purpose/integration: NV50/Tesla-era GR engine with object/channel bind hooks, trap decoding for many subunits, data-error name tables, context-program upload/init, and unit discovery. Important symbols: `nv50_gr_object_bind`, `nv50_gr_chan_bind/new`, many trap tables (`nv50_mp_exec_errors`, `nv50_mpc_traps`, `nv50_tex_traps`, `nv50_gr_intr_name`, `nv50_gr_trap_prop`), helpers `nv50_gr_prop_trap()`, `nv50_gr_mp_trap()`, `nv50_gr_tp_trap()`, `nv50_gr_trap_handler()`, `nv50_gr_intr()`, `nv50_gr_init()`, and `nv50_gr_new_()`. Dependencies: `nv50.h`, core client/gpuobj/FIFO APIs, `nvif/class.h`, channel lookup helpers, and external `nv50_grctx_init/fill()`. Risks/study notes: this is a dense HW-abstraction file with many “unknown” or reset-based recovery paths; trap handling splits pre-`0xa0` and `>=0xa0` addressing and leaves some units only partially understood.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/nv50.h`
Purpose/integration: header for the NV50 shared GR implementation and thin chipset wrappers like `mcp79.c`/`mcp89.c`. Important symbols: `struct nv50_gr`, `struct nv50_gr_chan`, prototypes for constructor/init/intr/units/channel creation, `g84_gr_tlb_flush`, `nv50_gr_object`, and `nv50_grctx_init/fill()`. Risk/study note: this header exposes the small shared surface reused by several later wrappers, so class-table files stay tiny.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/priv.h`
Purpose/integration: common private GR interface used across all GR generations in this subset. Important symbols: `nvkm_gr_ctor()`, `nv04_gr_idle()`, `struct nvkm_gr_func` with lifecycle/interrupt/tile/context-switch/class hooks, and external declarations for shared bitfield/object tables such as `nv04_gr_nsource`, `nv04_gr_object`, `nv10_gr_intr_name`, `nv10_gr_nstatus`, `nv50_data_error_names`. Risk/study note: this is the core vtable contract; understanding any generation file means mapping which `nvkm_gr_func` slots it fills.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/regs.h`
Purpose/integration: centralized register/bitfield map for legacy through NV50-era GR engines. Important symbols: hundreds of `NVxx_PGRAPH_*` addresses and bit definitions, including interrupt bits, context-switch control, tile/zcomp registers, RDI/pipe registers, and status flags like `NV40_PGRAPH_STATUS_SYNC_STALL`. Risk/study note: this header is effectively the MMIO ABI for the GR code shown; aliases across generations share addresses, so misuse of a macro can silently affect multiple implementations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/tu102.c`
Purpose/integration: TU102/Turing GR specialization on top of the visible `gf100` framework, mostly wiring generation-specific init helpers and firmware packaging. Important symbols: `tu102_gr_init_fecs_exceptions()`, `tu102_gr_init_fs()`, `tu102_gr_init_zcull()`, `tu102_gr_init_gpc_mmu()`, static `tu102_gr` `gf100_gr_func`, many `MODULE_FIRMWARE()` declarations for TU10x FECS/GPCCS/context binaries, `tu102_gr_av_to_init_veid()`, `tu102_gr_fwif[]`, and `tu102_gr_new()` with GSP gate. Dependencies: external `gf100/gk104/gm200/gp100/gp102/gv100` helpers and `ctxgf100.h`, plus `subdev/gsp.h`. Risks/study notes: most logic is orchestration around opaque shared helpers and firmware blobs; deployment failures here are as much about firmware presence and GSP mode as code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/Kbuild`
Purpose/integration: build manifest for the PMPEG engine directory. Important configuration: includes `nv31.o`, `nv40.o`, `nv44.o`, `nv50.o`, and `g84.o`, which shows the engine is generation-split rather than fully shared. Study note: use this file to see which source files are actually linked into `nvkm-y`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/g84.c`
Purpose/integration: G84 PMPEG wrapper that reuses `nv50` PMPEG init/intr/common-class logic but exposes `G82_MPEG` as the supported user class. Important symbols: static `g84_mpeg` `nvkm_engine_func`, `g84_mpeg_new()`, and dependency on `nv50_mpeg_init`, `nv50_mpeg_intr`, `nv50_mpeg_cclass`, `nv31_mpeg_object`. Risk/study note: local behavior is almost entirely class-table selection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/nv31.c`
Purpose/integration: baseline PMPEG/VPE engine implementation with one active channel, method interception for DMA object binding, interrupt handling, and init. Important symbols: `nv31_mpeg_object_bind`, `nv31_mpeg_chan_new()`/dtor, `nv31_mpeg_tile()`, `nv31_mpeg_mthd_dma()`, `nv31_mpeg_mthd()`, `nv31_mpeg_intr()`, `nv31_mpeg_init()`, `nv31_mpeg_new_()`, and the `nv31_mpeg` function table. Dependencies: `nv31.h`, core client/gpuobj/FIFO helpers, FB/timer helpers, and `nvif/class.h`. Risks/study notes: DMA setup depends on interpreting object memory at `0x700000 + inst` and only accepts linear mappings; `nv31_mpeg_chan_new()` visibly keeps a single channel and returns `-EBUSY` if occupied, which makes this engine serialization-sensitive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/nv31.h`
Purpose/integration: PMPEG private header for NV31/NV40-style implementations. Important symbols: `struct nv31_mpeg`, `struct nv31_mpeg_func` with the `mthd_dma` hook, `struct nv31_mpeg_chan`, `nv31_mpeg_new_()`, and `nv31_mpeg_chan_new()`. Risk/study note: this header shows that later PMPEG variants mainly swap DMA-object decoding while keeping the engine shell.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/nv40.c`
Purpose/integration: NV40 PMPEG specialization that only overrides DMA-object decoding. Important symbols: `nv40_mpeg_mthd_dma()` reading DMA descriptors through `nvkm_instmem_rd32()`, static `nv40_mpeg` `nv31_mpeg_func`, and `nv40_mpeg_new()`. Dependencies: `nv31.h`, `subdev/instmem.h`, and the generic `nv31_mpeg_new_()` shell. Risk/study note: behavior diverges mainly in how memory-space bits are mapped into `0x00b300`, so PMPEG address-space bugs on NV40-family hardware concentrate here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/nv44.c`
Purpose/integration: NV44 PMPEG implementation with per-channel bound context objects and instance-based interrupt/channel lookup. Important symbols: `struct nv44_mpeg`, `struct nv44_mpeg_chan`, `nv44_mpeg_chan_bind/fini/dtor/new`, `nv44_mpeg_mthd()`, `nv44_mpeg_intr()`, static `nv44_mpeg` engine func, and `nv44_mpeg_new()`. Dependencies: `priv.h`, core client/gpuobj/FIFO helpers, and `nv40_mpeg_mthd_dma()` for DMA-object handling. Risks/study notes: unlike NV31 it tracks a list of channels by bound instance address, so bind lifetime matters; the bound object hard-codes register seed `0x02001ec1` at word `0x78`, which is one of the few visible ABI anchors.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/nv50.c`
Purpose/integration: NV50-style PMPEG engine with a simplified channel class object and lighter interrupt handling. Important symbols: `nv50_mpeg_cclass_bind`, exported `nv50_mpeg_cclass`, `nv50_mpeg_intr()`, `nv50_mpeg_init()`, static `nv50_mpeg` engine func, and `nv50_mpeg_new()`. Dependencies: `priv.h`, GPU-object/object/timer helpers, `nv31_mpeg_object`, and `nvif/class.h`. Risks/study notes: the interrupt path only explicitly handles the initial bind event; any richer PMPEG command faulting would currently only be logged, not recovered.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/priv.h`
Purpose/integration: shared PMPEG declarations. Important symbols: `nv31_mpeg_init()`, `nv31_mpeg_tile()`, `nv31_mpeg_object`, `nv40_mpeg_mthd_dma()`, `nv50_mpeg_init()`, `nv50_mpeg_intr()`, and `nv50_mpeg_cclass`. Risk/study note: this header is the small reuse surface explaining why the PMPEG generation wrappers are so short.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msenc/Kbuild`
Purpose/integration: build manifest for `msenc`. Important configuration: `base.o` is commented out, so nothing from this directory is linked by this Kbuild snippet. Study note: in this subset, `msenc` is effectively disabled at build time.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/Kbuild`
Purpose/integration: build manifest for the `mspdec` video decode falcon engine. Important configuration: includes `base.o`, `g98.o`, `gt215.o`, `gf100.o`, and `gk104.o`, showing a shared base constructor plus small generation wrappers. Study note: use this to map which generations are implemented in the visible subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/base.c`
Purpose/integration: generic constructor for MSPDEC engines. Important symbols: `nvkm_mspdec_new_()` and its fixed MMIO/falcon base `0x085000`, delegating the real behavior to `nvkm_falcon_new_()`. Risk/study note: all generation files here are thin wrappers over this fixed-address falcon shell.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/g98.c`
Purpose/integration: G98 MSPDEC variant. Important symbols: `g98_mspdec_init()` writing `0x085010`/`0x08501c`, static `g98_mspdec` `nvkm_falcon_func`, and `g98_mspdec_new()` exposing `G98_MSPDEC`. Risk/study note: local logic is minimal and mostly register-mask seeding plus class selection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/gf100.c`
Purpose/integration: GF100 MSPDEC variant with slightly different init masks than G98. Important symbols: `gf100_mspdec_init()`, static `gf100_mspdec` func table, `gf100_mspdec_new()`, and class `GF100_MSPDEC`. Risk/study note: the only visible delta is register values (`fff2` vs `ffd2`/`fff2` mix on G98), so shared falcon behavior dominates.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/gk104.c`
Purpose/integration: GK104 MSPDEC wrapper reusing the GF100 init routine. Important symbols: static `gk104_mspdec` function table, `gk104_mspdec_new()`, and class `GK104_MSPDEC`. Risk/study note: a pure class-generation wrapper.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/gt215.c`
Purpose/integration: GT215/GT212 MSPDEC wrapper reusing the G98 init routine. Important symbols: static `gt215_mspdec`, `gt215_mspdec_new()`, and class `GT212_MSPDEC`. Risk/study note: local content only chooses the exposed class and init variant.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/priv.h`
Purpose/integration: shared private header for MSPDEC wrappers. Important symbols: `nvkm_mspdec_new_()`, `g98_mspdec_init()`, and `gf100_mspdec_init()`. Study note: this header makes the wrapper pattern obvious: fixed constructor plus reused init routines.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msppp/Kbuild`
Purpose/integration: build manifest for the `msppp` falcon engine. Important configuration: includes `base.o`, `g98.o`, `gt215.o`, and `gf100.o`. Study note: no GK104-like wrapper is built in this subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msppp/base.c`
Purpose/integration: generic constructor for MSPPP engines. Important symbols: `nvkm_msppp_new_()` and its fixed falcon base address `0x086000`. Risk/study note: like MSPDEC/MSVLD, nearly all per-generation variance is outside this file.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msppp/g98.c`
Purpose/integration: G98 MSPPP wrapper. Important symbols: `g98_msppp_init()` programming `0x086010`/`0x08601c`, static `g98_msppp` function table, and `g98_msppp_new()` with class `G98_MSPPP`. Risk/study note: visible behavior is only init-mask and class wiring.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msppp/gf100.c`
Purpose/integration: GF100 MSPPP variant. Important symbols: `gf100_msppp_init()`, static `gf100_msppp`, and `gf100_msppp_new()` with class `GF100_MSPPP`. Risk/study note: same wrapper pattern as MSPDEC, with updated init values.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msppp/gt215.c`
Purpose/integration: GT215/GT212 MSPPP wrapper reusing G98 init behavior. Important symbols: static `gt215_msppp`, `gt215_msppp_new()`, and class `GT212_MSPPP`. Study note: only generation/class wiring is local.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msppp/priv.h`
Purpose/integration: shared MSPPP declarations. Important symbols: `nvkm_msppp_new_()` and `g98_msppp_init()`. Study note: this header is intentionally tiny because wrappers only vary by init function and class ID.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/Kbuild`
Purpose/integration: build manifest for the `msvld` falcon engine. Important configuration: includes `base.o`, `g98.o`, `gt215.o`, `mcp89.o`, `gf100.o`, and `gk104.o`, so MCP89 gets an explicit wrapper here. Study note: this is the widest set among the falcon video-decode sub-engines in the prompt.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/base.c`
Purpose/integration: generic constructor for MSVLD engines. Important symbols: `nvkm_msvld_new_()` with fixed falcon base `0x084000`. Risk/study note: the entire family depends on the shared falcon framework and this base address.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/g98.c`
Purpose/integration: G98 MSVLD wrapper. Important symbols: `g98_msvld_init()` writing `0x084010`/`0x08401c`, static `g98_msvld`, and `g98_msvld_new()` exposing `G98_MSVLD`. Risk/study note: only register seeding and class wiring are visible here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/gf100.c`
Purpose/integration: GF100 MSVLD variant with updated init values. Important symbols: `gf100_msvld_init()`, static `gf100_msvld`, and `gf100_msvld_new()` for class `GF100_MSVLD`. Risk/study note: thin wrapper over the base constructor.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/gk104.c`
Purpose/integration: GK104 MSVLD wrapper reusing `gf100_msvld_init()`. Important symbols: static `gk104_msvld`, `gk104_msvld_new()`, and class `GK104_MSVLD`. Study note: no local algorithmic behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/gt215.c`
Purpose/integration: GT215/GT212 MSVLD wrapper reusing `g98_msvld_init()`. Important symbols: static `gt215_msvld`, `gt215_msvld_new()`, and class `GT212_MSVLD`. Study note: another pure wrapper.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/mcp89.c`
Purpose/integration: MCP89 MSVLD wrapper using the older init routine but a distinct class ID. Important symbols: static `mcp89_msvld`, `mcp89_msvld_new()`, and class `IGT21A_MSVLD`. Risk/study note: this file is the class-map bridge for the MCP89 generation within the MSVLD family.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/msvld/priv.h`
Purpose/integration: shared MSVLD declarations. Important symbols: `nvkm_msvld_new_()`, `g98_msvld_init()`, and `gf100_msvld_init()`. Study note: mirrors the same constructor-plus-init reuse pattern as MSPDEC/MSPPP.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/Kbuild`
Purpose/integration: build manifest for modern `nvdec`. Important configuration: includes `base.o`, `gm107.o`, `tu102.o`, and `ga102.o`. Study note: the subset shows a generic base plus two “no firmware” generation families and a Turing wrapper reusing Maxwell-era firmware interface data.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/base.c`
Purpose/integration: generic NVDEC engine constructor layered over `nvkm_engine` plus `nvkm_falcon`. Important symbols: `nvkm_nvdec_dtor`, static `nvkm_nvdec` engine func, and `nvkm_nvdec_new_()` which allocates the engine, loads a firmware interface via `nvkm_firmware_load()`, stores `nvdec->func`, and constructs the falcon at caller-provided `addr`. Dependencies: `priv.h`, `core/firmware.h`, and the falcon framework. Risks/study notes: firmware loading is a hard gate here (`-ENODEV` on failure), so availability/configuration matter as much as code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/ga102.c`
Purpose/integration: GA102 NVDEC specialization with explicit falcon control/reset/DMA hooks and no-firmware fallback wiring. Important symbols: `ga102_nvdec_flcn`, `ga102_nvdec`, `ga102_nvdec_nofw()`, `ga102_nvdec_fwif[]`, and `ga102_nvdec_new()` using base address `0x848000` plus a GSP gate. Dependencies: external `gm200_flcn_*` and `ga102_flcn_*` helpers, `subdev/gsp.h`, and the base constructor. Risks/study notes: this file is mostly a falcon capability descriptor; if GSP RM is active it refuses creation with `-ENODEV`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/gm107.c`
Purpose/integration: GM107 NVDEC baseline with a simple falcon descriptor and no-firmware loader. Important symbols: `gm107_nvdec_flcn`, `gm107_nvdec`, `gm107_nvdec_nofw()`, exported `gm107_nvdec_fwif[]`, and `gm107_nvdec_new()`. Dependencies: falcon helpers like `gm200_flcn_disable/enable`, `gm200_flcn_imem_pio/dmem_pio`, and the base constructor with address `0`. Study note: this file supplies the reusable firmware interface that `tu102.c` later reuses.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/priv.h`
Purpose/integration: shared NVDEC private types and constructor declaration. Important symbols: `struct nvkm_nvdec_func` with `flcn` and `sclass`, `struct nvkm_nvdec_fwif`, exported `gm107_nvdec_fwif[]`, and `nvkm_nvdec_new_()`. Study note: the `fwif` abstraction is the key integration point between firmware selection and falcon construction.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/tu102.c`
Purpose/integration: TU102 NVDEC wrapper. Important symbols: `tu102_nvdec_new()`, GSP gate via `nvkm_gsp_rm()`, and reuse of `gm107_nvdec_fwif` with base address `0`. Risk/study note: there is no TU102-specific falcon descriptor here; behavior is inherited entirely from the GM107 firmware interface unless blocked by GSP mode.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/Kbuild`
Purpose/integration: build manifest for `nvenc`. Important configuration: includes `base.o`, `gm107.o`, and `tu102.o`. Study note: only a generic base, a GM107 descriptor, and a Turing wrapper are visible.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/base.c`
Purpose/integration: generic NVENC engine constructor, paralleling NVDEC but without an address parameter. Important symbols: `nvkm_nvenc_dtor`, static `nvkm_nvenc` engine func, and `nvkm_nvenc_new_()` which allocates the engine, loads firmware interface data, stores `nvenc->func`, and constructs the falcon with address `0`. Dependencies: `priv.h`, `core/firmware.h`, falcon framework. Risks/study notes: again, firmware loading is the main creation gate; the visible engine func exposes no classes itself.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/gm107.c`
Purpose/integration: GM107 NVENC baseline firmware interface with an empty falcon function descriptor. Important symbols: `gm107_nvenc_flcn`, `gm107_nvenc`, `gm107_nvenc_nofw()`, exported `gm107_nvenc_fwif[]`, and `gm107_nvenc_new()`. Study note: this is more of a placeholder descriptor than a feature-rich implementation in the visible subset.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/priv.h`
Purpose/integration: shared NVENC private declarations. Important symbols: `struct nvkm_nvenc_func`, `struct nvkm_nvenc_fwif`, exported `gm107_nvenc_fwif[]`, and `nvkm_nvenc_new_()`. Study note: the visible NVENC family is currently very thin and entirely driven by this firmware-interface abstraction.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/tu102.c`
Purpose/integration: TU102 NVENC wrapper. Important symbols: `tu102_nvenc_new()`, GSP-mode check, and reuse of `gm107_nvenc_fwif`. Risk/study note: like TU102 NVDEC, the visible specialization is only a GSP gate; there is no TU102-specific NVENC falcon behavior in this prompt.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec/Kbuild`
Purpose/integration: build manifest for `sec`. Important configuration: only `nvkm/engine/sec/g98.o` is included, and that source is not shown in the prompt. Study note: this file only tells you that the security engine has at least a G98 implementation in the broader tree.
