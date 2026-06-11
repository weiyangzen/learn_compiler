## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/nv04.c`
Purpose/role: NV04-era instance memory backend using the PRAMIN aperture at `0x700000`; allocates/frees instmem objects and handles suspend/resume preservation. Important symbols: `struct nv04_instmem`, `struct nv04_instobj`, `nv04_instobj_{rd32,wr32,acquire,dtor}`, `nv04_instmem_{oneinit,suspend,resume}`, and the `nv04_instmem` function table. Dependencies: `priv.h`, `nvkm_mm`, `nvkm_memory_new`, `nvkm_ramht_new`, BAR helpers, raw device MMIO helpers. Risks/study notes: `zero` argument is ignored by allocation path, `nv04_instobj_release()` is empty, fixed reservations (`vbios`, `RAMHT`, `RAMFC`, `RAMRO`) encode hardware layout assumptions, and error unwinding in `nv04_instobj_new()` relies on later object destruction.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/nv40.c`
Purpose/role: NV40 instmem backend that maps BAR2/PRAMIN directly with `ioremap_wc()` instead of indirect `0x700000` access. Important symbols: `struct nv40_instmem` adds `iomem`; `nv40_instobj_ptrs` does native IO reads/writes; `nv40_instmem_oneinit()` computes reserved space from chipset/GR class and seeds `vbios`/`ramht`/`ramro`/`ramfc`. Dependencies: `priv.h`, `ramht`, `engine/gr/nv40.h`, `nvkm_mm`, BAR resource accessors. Risks/study notes: reserved-space sizing is chipset-specific “magic”; `zero` still unused; BAR mapping failure aborts constructor after `nvkm_instmem_ctor()` with no partial-object cleanup visible here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/nv50.c`
Purpose/role: NV50+ instmem wrapper over generic RAM allocations, with fast BAR2 mappings when available and slow BAR0-window fallback otherwise. Important symbols: `struct nv50_instobj` tracks backing `ram`, optional BAR VMA, refcounted CPU maps, and LRU state; `nv50_instobj_kmap()` allocates/evicts BAR2 mappings; `nv50_instobj_{acquire,release,boot,bar2}` coordinate mapping lifetime; `nv50_instmem_set_bar0_window_addr()` programs `0x001700`. Dependencies: `core/memory.h`, BAR/FB/GSP/MMU subdev APIs, `nv04_instmem_suspend/resume` reuse, `r535_instmem_new()` for GSP-managed devices. Risks/study notes: concurrency is subtle (`mutex`, `spinlock`, `refcount`, memory barriers); eviction/LRU correctness is critical; `zero` allocation flag is ignored here too because `nvkm_ram_get(..., true, true, ...)` hardcodes behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/instmem/priv.h`
Purpose/role: private instmem interface defining backend ops and shared instobj helpers. Important symbols: `struct nvkm_instmem_func` (lifecycle, IO, memory allocation/wrapping, BAR0 window programming), `struct nvkm_instobj`, constructors/destructors, `r535_instmem_new()`. Dependencies: public `subdev/instmem.h`, `core/memory.h`. Risks/study notes: this is the ABI contract across `nv04`/`nv40`/`nv50`; backends selectively leave ops NULL, so callers must respect optionality.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/Kbuild`
Purpose/role: build manifest for LTC subdevice objects across GPU generations. Important configuration: always includes `base.o` plus per-chip implementations from `gf100` through `ga102`. Dependencies/integration: ties subdevice sources into `nvkm-y`. Risks/study notes: no conditional logic here; chipset selection happens in C constructors elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/base.c`
Purpose/role: common LTC control layer for tag clearing, ZBC programming, invalidate/flush, and subdev lifecycle glue. Important symbols: `nvkm_ltc_tags_clear()`, `nvkm_ltc_zbc_{color,depth,stencil}_get()`, `nvkm_ltc_{invalidate,flush}`, `nvkm_ltc_new_()`, and the `nvkm_subdev_func` wrapper. Dependencies: `priv.h`, `core/memory.h`, mutex-protected `ltc->func` callbacks. Risks/study notes: assumes backend provides valid `cbc_*` and ZBC hooks; `BUG_ON` in tag clear enforces strict tag bounds; init replays cached ZBC state into hardware.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/ga102.c`
Purpose/role: GA102 LTC backend specialization, mostly reusing GP100/GM107/GP102 helpers with a new color-clear register sequence. Important symbols: `ga102_ltc_zbc_clear_color()`, `ga102_ltc` function table, `ga102_ltc_new()` GSP gate. Dependencies: `priv.h`, `subdev/gsp.h`, reused helpers from visible LTC files. Risks/study notes: constructor returns `-ENODEV` when GSP RM is active, so native path intentionally excludes that environment.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gf100.c`
Purpose/role: first major LTC implementation; handles CBC clear/wait, ZBC color/depth programming, interrupt decode, invalidate/flush, and tag-RAM allocation. Important symbols: `gf100_ltc_cbc_{clear,wait}`, `gf100_ltc_lts_intr_name`, `gf100_ltc_intr`, `gf100_ltc_oneinit_tag_ram()`, `gf100_ltc_oneinit()`, `gf100_ltc_init()`, and `gf100_ltc` func table. Dependencies: `subdev/fb.h`, `subdev/timer.h`, `nvkm_ram_get`, `fb->tags.mm`, MMIO register programming. Risks/study notes: tag memory sizing is explicitly over-cautious/TODO, many register constants are undocumented magic, and interrupt logging depends on bitfield table completeness.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gk104.c`
Purpose/role: GK104 LTC variant with mostly GF100 behavior but a different init register sequence. Important symbols: `gk104_ltc_init()`, `gk104_ltc` table, `gk104_ltc_new()`. Dependencies: reuses GF100 oneinit/interrupt/CBC/ZBC/invalidate/flush helpers. Risks/study notes: small delta file; study it as a register-layout override rather than a standalone implementation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gm107.c`
Purpose/role: Maxwell LTC backend with new CBC/ZBC registers, interrupt layout, and part-mask discovery. Important symbols: `gm107_ltc_cbc_{clear,wait}`, `gm107_ltc_zbc_{clear_color,clear_depth}`, `gm107_ltc_intr{,_lts}`, `gm107_ltc_oneinit()`, `gm107_ltc_init()`, `gm107_ltc` table. Dependencies: `subdev/fb.h`, `subdev/timer.h`, reuses `gf100_ltc_oneinit_tag_ram()` and invalidate/flush. Risks/study notes: slice/part detection changed to different registers; interrupt base/stride changed from GF100, so mixing helpers incorrectly would mis-handle faults.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gm200.c`
Purpose/role: GM200 LTC specialization with simplified part-count discovery and a minimal init hook. Important symbols: `gm200_ltc_oneinit()`, `gm200_ltc_init()`, `gm200_ltc` table. Dependencies: reuses GM107 interrupt/CBC/ZBC helpers and GF100 tag-RAM allocation/flush/invalidate. Risks/study notes: init only writes `tag_base`; any missing enable bits must come from inherited hardware defaults or other code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gp100.c`
Purpose/role: Pascal GP100 LTC backend. Important symbols: `gp100_ltc_intr()` uses a new top-level mask register, `gp100_ltc_oneinit()` only records `ltc_nr/lts_nr`, `gp100_ltc_init()` is intentionally empty/TODO, and `gp100_ltc` table wires inherited helpers. Dependencies: reuses GM107 CBC/ZBC and GF100 invalidate/flush. Risks/study notes: tag RAM allocation and init are marked `XXX/TBD`, so this backend is visibly incomplete relative to earlier generations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gp102.c`
Purpose/role: GP102 extension that adds ZBC stencil programming and blocks native bring-up when GSP RM is active. Important symbols: `gp102_ltc_zbc_clear_stencil()`, `gp102_ltc` table, `gp102_ltc_new()`. Dependencies: `subdev/gsp.h`, GP100/GM107/GF100 helper reuse. Risks/study notes: another small override file; GSP gating changes device availability semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/gp10b.c`
Purpose/role: Tegra GP10B LTC backend with custom init to publish LTC count and optional IOMMU stream ID. Important symbols: `gp10b_ltc_init()`, `gp10b_ltc` table, `gp10b_ltc_new()`. Dependencies: `tegra_dev_iommu_get_stream_id()` plus inherited GP100/GM107/GF100 helpers. Risks/study notes: init behavior is SoC-specific; note the somewhat unusual truthiness check around `tegra_dev_iommu_get_stream_id()` before writing SID.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/priv.h`
Purpose/role: private LTC interface and cross-generation helper declarations. Important symbols: `struct nvkm_ltc_func` (oneinit/init/intr/CBC/ZBC/flush hooks), exported helper prototypes, interrupt-name table. Dependencies: public `subdev/ltc.h`, `core/enum.h`. Risks/study notes: backend composition is heavily mix-and-match; this header shows exactly which helpers are intended for reuse.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/Kbuild`
Purpose/role: build manifest for MC (master control) subdevice implementations from NV04 through GA100. Important configuration: includes common `base.o` and many chipset-specific files. Dependencies/integration: feeds `nvkm-y`. Risks/study notes: constructor selection is elsewhere; this file just guarantees all variants are linkable.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/base.c`
Purpose/role: common MC control layer for subdevice interrupt masking and engine reset/enable/disable operations. Important symbols: `nvkm_mc_{intr_mask,reset,disable,enable,enabled}`, `nvkm_mc_reset_mask()`, `nvkm_mc_new_()`, and base subdev init/dtor. Dependencies: `priv.h`, `core/option.h`, `subdev/top.h`, generic interrupt framework (`nvkm_intr_add`, block/allow). Risks/study notes: reset mask resolution first consults `nvkm_top_reset()` then static tables; behavior depends on accurate `nvkm_mc_map` tables and optional `noauto` flags.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/g84.c`
Purpose/role: G84 MC tables for reset and interrupt routing. Important symbols: `g84_mc_reset[]`, `g84_mc_intrs[]`, `g84_mc` func table, `g84_mc_new()`. Dependencies: reuses `nv50_mc_init`, `nv04_mc_intr`, `nv04_mc_device`. Risks/study notes: mostly declarative; correctness lives in bitmask tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/g98.c`
Purpose/role: G98 MC variant with different video/security engine mappings. Important symbols: `g98_mc_reset[]`, `g98_mc_intrs[]`, `g98_mc` table. Dependencies: same runtime helpers as `g84.c`. Risks/study notes: note engine renames (`MSVLD`, `SEC`, `MSPDEC`, `MSPPP`) and their matching interrupt/reset bits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/ga100.c`
Purpose/role: GA100 MC backend with direct enable/disable state in register `0x000600` and no interrupt/reset tables. Important symbols: `ga100_mc_device_{disable,enable,enabled}`, `ga100_mc_init()`, `ga100_mc` table, `ga100_mc_new()` GSP gate. Dependencies: `subdev/gsp.h`, base MC constructor. Risks/study notes: double `nvkm_rd32()` reads after writes imply required posting/ordering; constructor intentionally rejects GSP-managed devices.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gf100.c`
Purpose/role: Fermi MC backend adding non-stall interrupt support, PMU reset exclusion flagging, LTC/privring/therm routing, and `unk260` write hook. Important symbols: `gf100_mc_reset[]`, `gf100_mc_intrs[]`, `gf100_mc_unk260()`, `gf100_mc` table. Dependencies: reuses `nv50_mc_init`, `gt215_mc_intr`, `nv04_mc_device`. Risks/study notes: interrupt table includes dual CE instances and nonstall leaf behavior; `unk260` is intentionally opaque.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gk104.c`
Purpose/role: GK104 MC backend with pared-down reset table and TOP interrupt routing. Important symbols: `gk104_mc_reset[]`, `gk104_mc_intrs[]`, `gk104_mc` table. Dependencies: reuses `gt215_mc_intr`, `nv50_mc_init`, `nv04_mc_device`, `gf100_mc_unk260`. Risks/study notes: TOP has two entries, one selective and one catch-all mask, so ordering/semantics of interrupt decoder matter.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gk20a.c`
Purpose/role: GK20A MC backend that simply reuses GK104 interrupt/reset definitions with Tegra-compatible constructor selection. Important symbols: `gk20a_mc` table, `gk20a_mc_new()`. Dependencies: `gt215_mc_intr`, `nv50_mc_init`, `gk104_mc_intrs`, `gk104_mc_reset`, `nv04_mc_device`. Risks/study notes: extremely thin wrapper; platform-specific differences are handled outside this file.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gp100.c`
Purpose/role: GP100 MC backend with new interrupt arm/block registers at `0x160/0x180`, FAULT routing, and GSP gating. Important symbols: `gp100_mc_intrs[]`, `gp100_mc_intr_{allow,block,rearm,unarm}`, `gp100_mc_intr` func table, `gp100_mc` table. Dependencies: `subdev/gsp.h`, `nv04_mc_intr_pending`, `nv50_mc_init`, `gk104_mc_reset`. Risks/study notes: multi-leaf interrupt handling is backend-specific here; native path disabled under GSP RM.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gp10b.c`
Purpose/role: GP10B MC variant with custom init enabling everything and taking blocks out of ELPG. Important symbols: `gp10b_mc_init()`, `gp10b_mc` table, `gp10b_mc_new()`. Dependencies: reuses `gp100_mc_intr`, `gp100_mc_intrs`, `gk104_mc_reset`, `nv04_mc_device`. Risks/study notes: SoC power-management register `0x00020c` is the key delta.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/gt215.c`
Purpose/role: GT215 MC backend defining CE/video interrupt/reset tables and custom interrupt mask writes to `0x000640`. Important symbols: `gt215_mc_reset[]`, `gt215_mc_intrs[]`, `gt215_mc_intr_{allow,block}`, `gt215_mc_intr` func table, `gt215_mc` table. Dependencies: `nv50_mc_init`, `nv04_mc_intr_pending/unarm/rearm`, `nv04_mc_device`. Risks/study notes: file defines both the reusable interrupt controller and one chipset table instance.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/nv04.c`
Purpose/role: foundational MC backend for early chips: engine reset bits, device enable/disable state in `0x000200`, and simple interrupt arm/pending logic. Important symbols: `nv04_mc_reset[]`, `nv04_mc_device`, `nv04_mc_intrs[]`, `nv04_mc_intr_{pending,unarm,rearm}`, `nv04_mc_init()`, `nv04_mc` table. Dependencies: base MC framework only. Risks/study notes: this file supplies reusable primitives used by many later generations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/nv11.c`
Purpose/role: NV11 MC variant adjusting only the display interrupt mask. Important symbols: `nv11_mc_intrs[]`, `nv11_mc` table. Dependencies: reuses NV04 init/intr/device/reset. Risks/study notes: purely declarative delta.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/nv17.c`
Purpose/role: NV17 MC variant adding MPEG reset and interrupt routing. Important symbols: `nv17_mc_reset[]`, `nv17_mc_intrs[]`, `nv17_mc` table. Dependencies: reuses NV04 init/intr/device. Risks/study notes: `nv17` tables are later reused by `nv44`/`nv50`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/nv44.c`
Purpose/role: NV44 MC init override for PRAMIN-related registers while otherwise using NV17 tables. Important symbols: `nv44_mc_init()`, `nv44_mc` table. Dependencies: `nv17_mc_intrs`, `nv17_mc_reset`, `nv04_mc_intr`, `nv04_mc_device`. Risks/study notes: register shuffling around `0x001700` mirrors memory-window setup assumptions.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/nv50.c`
Purpose/role: NV50 MC backend with updated interrupt masks and simple “everything on” init. Important symbols: `nv50_mc_intrs[]`, `nv50_mc_init()`, `nv50_mc` table. Dependencies: `nv04_mc_intr`, `nv04_mc_device`, `nv17_mc_reset`. Risks/study notes: later generations often inherit `nv50_mc_init()`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/priv.h`
Purpose/role: private MC interface declaring backend tables, device hooks, and interrupt helpers. Important symbols: `struct nvkm_mc_map`, `struct nvkm_mc_func`, exported base/generation helpers and tables. Dependencies: public `subdev/mc.h`. Risks/study notes: shows the MC backend contract clearly: init, interrupt controller, reset table, device enable hooks, optional `unk260`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/Kbuild`
Purpose/role: build manifest for MMU, memory, VMM, and user-facing object layers across many generations. Important configuration: includes chipset MMU backends, `mem*`, `vmm*`, `umem`, `ummu`, and `uvmm`. Dependencies/integration: aggregates the full Nouveau MMU stack. Risks/study notes: split demonstrates architecture layers: hardware MMU backend, allocation/mapping helpers, virtual memory manager, and user object wrappers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/base.c`
Purpose/role: generic MMU core covering page-table caching/suballocation, heap/type discovery, optional global VMM creation, and subdev lifecycle. Important symbols: `nvkm_mmu_pt{c,p}_{get,put}`, `nvkm_mmu_type()/heap()/host()/vram()`, `nvkm_mmu_ctor()`, `nvkm_mmu_new_()`, base oneinit/init/dtor. Dependencies: `ummu.h`, `vmm.h`, BAR/FB subdevs, `nvkm_memory_new`, `nvkm_vmm_new`. Risks/study notes: PT cache heuristics (`refs < 8`), sub-allocated PT logic for small-align LPTs, and memory-type ordering materially affect performance/behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/g84.c`
Purpose/role: G84 MMU backend descriptor for NV50-class MMU/VMM/memory interfaces. Important symbols: `g84_mmu` function table with `dma_bits=40`, NVIF class IDs, `nv50_mem_*`, `nv50_vmm_new`, `nv50_mmu_kind`, `kind_sys=true`. Dependencies: `mem.h`, `vmm.h`, `nvif/class.h`. Risks/study notes: pure configuration file; it maps user-visible classes to backend constructors.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gf100.c`
Purpose/role: GF100 MMU backend descriptor plus 256-entry compressed-kind translation table. Important symbols: `gf100_mmu_kind()`, `gf100_mmu` function table using `gf100_mem_*` and `gf100_vmm_new`. Dependencies: `mem.h`, `vmm.h`, NVIF class constants. Risks/study notes: `kind[]` table is ABI-relevant for compression/storage-type semantics; invalid marker is `0xff`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gh100.c`
Purpose/role: GH100 MMU descriptor using GF100-style MMU/memory classes but GH100 VMM constructor and `tu102` kind table, routed through `r535_mmu_new()`. Important symbols: `gh100_mmu`, `gh100_mmu_new()`. Dependencies: `mem.h`, `vmm.h`, NVIF classes, R535 wrapper. Risks/study notes: copyright year 2025 stands out; this path is explicitly RM-mediated rather than native.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gk104.c`
Purpose/role: GK104 MMU descriptor: GF100 MMU/mem classes with `gk104_vmm_new`. Important symbols: `gk104_mmu` table, `gk104_mmu_new()`. Dependencies: `gf100_mem_*`, `gf100_mmu_kind`. Risks/study notes: another thin descriptor layer.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gk20a.c`
Purpose/role: GK20A MMU descriptor for Tegra, exposing only user mapping (`umap`) and a Tegra-specific VMM constructor. Important symbols: `gk20a_mmu` table, `gk20a_mmu_new()`. Dependencies: `gf100_mem_map`, `gk20a_vmm_new`, `gf100_mmu_kind`. Risks/study notes: no `vram` allocator hook is supplied in `.mem`, so allocation capabilities differ from desktop GF100-style backends.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gm200.c`
Purpose/role: GM200 MMU descriptor plus updated 256-entry kind table and choice between normal/fixed VMM layouts based on `device->fb->page`. Important symbols: `gm200_mmu_kind()`, `gm200_mmu`, `gm200_mmu_fixed`, `gm200_mmu_new()`. Dependencies: `subdev/fb.h`, `gf100_mem_*`, `gm200_vmm_new{,_fixed}`. Risks/study notes: `kind` table extends GF100 semantics (extra `0x2a/0x2b` mappings); runtime VMM layout switch is hardware-memory-layout sensitive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gm20b.c`
Purpose/role: GM20B/Tegra counterpart to GM200, again selecting fixed vs normal VMM layout. Important symbols: `gm20b_mmu`, `gm20b_mmu_fixed`, `gm20b_mmu_new()`. Dependencies: `subdev/fb.h`, `gf100_mem_map`, `gm200_mmu_kind`, `gm20b_vmm_new{,_fixed}`. Risks/study notes: like `gk20a`, allocation hook is absent and only user mapping is exposed.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gp100.c`
Purpose/role: GP100 MMU descriptor with 47 DMA bits and optional fallback to GM200 layout controlled by `GP100MmuLayout` config option. Important symbols: `gp100_mmu`, `gp100_mmu_new()`. Dependencies: `core/option.h`, `gf100_mem_*`, `gp100_vmm_new`, `gm200_mmu_new`. Risks/study notes: config knob changes major address-space layout behavior at runtime.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gp10b.c`
Purpose/role: GP10B/Tegra MMU descriptor mirroring GP100 but with Tegra VMM constructor and GM20B fallback. Important symbols: `gp10b_mmu`, `gp10b_mmu_new()`. Dependencies: `core/option.h`, `gf100_mem_map`, `gp10b_vmm_new`, `gm20b_mmu_new`. Risks/study notes: same `GP100MmuLayout` option affects SoC path too.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gv100.c`
Purpose/role: GV100 MMU descriptor using GP100-class VMM and GM200 kind semantics. Important symbols: `gv100_mmu`, `gv100_mmu_new()`. Dependencies: `gf100_mem_*`, `gv100_vmm_new`. Risks/study notes: straightforward descriptor layer.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/mcp77.c`
Purpose/role: MCP77 MMU descriptor for NV50-class memory/VMM with different VMM constructor. Important symbols: `mcp77_mmu`, `mcp77_mmu_new()`. Dependencies: `nv50_mem_*`, `mcp77_vmm_new`, `nv50_mmu_kind`. Risks/study notes: thin configuration only.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/mem.c`
Purpose/role: generic memory-object implementation for host/system-backed allocations and mapping helpers into VMMs. Important symbols: `struct nvkm_mem`, `nvkm_mem_{target,page,addr,size}`, DMA vs SGL map funcs, `nvkm_mem_new_host()`, `nvkm_mem_new_type()`, `nvkm_mem_map_host()`. Dependencies: `core/memory.h`, `nvif` unpack/version helpers, DMA API, VMM mapping API. Risks/study notes: destructor only frees internally allocated pages; externally supplied DMA/SGL mode depends on caller ownership, and partial allocation failures rely on object teardown for cleanup.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/mem.h`
Purpose/role: private declarations for generic/system and generation-specific memory alloc/map helpers. Important symbols: `nvkm_mem_new_type()`, `nvkm_mem_map_host()`, `nv04/nv50/gf100_mem_{new,map}` prototypes. Dependencies: `priv.h`. Risks/study notes: simple dispatch header tying MMU backend descriptors to allocator implementations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memgf100.c`
Purpose/role: GF100+ VRAM allocation and BAR1 mapping helpers for user memory objects. Important symbols: `gf100_mem_map()` builds `gf100_vmm_map_v0` and BAR1 VMA; `gf100_mem_new()` selects normal vs mixed RAM heap and honors `contig`. Dependencies: `core/memory.h`, BAR/FB subdevs, NVIF `if900b/if900d` structs. Risks/study notes: mapping path leaks intent that BAR1 mapping is the user-visible IO exposure; heap choice depends on `NVKM_MEM_DISP|COMP` flags.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memnv04.c`
Purpose/role: NV04-era VRAM memory allocation and direct BAR1 address calculation without VMA allocation. Important symbols: `nv04_mem_map()`, `nv04_mem_new()`. Dependencies: `core/memory.h`, `subdev/fb.h`, `nvif/if000b.h`. Risks/study notes: returns `*pvma = ERR_PTR(-ENODEV)` to signal “mapped by fixed BAR address, no VMA object”; consumers must tolerate that convention.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/memnv50.c`
Purpose/role: NV50 VRAM memory allocation and BAR1 VMM mapping helpers with compression/bank-swizzle parameters. Important symbols: `nv50_mem_map()`, `nv50_mem_new()`. Dependencies: BAR/FB subdevs, NVIF `if500b/if500d`. Risks/study notes: `bankswz` selects allocator type `0x02`; unlike GF100 path, `comp` is passed via map args rather than heap selection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/nv04.c`
Purpose/role: base NV04 MMU descriptor: 32-bit DMA, NV04 memory and VMM classes, global VMM mode enabled. Important symbols: `nv04_mmu`, `nv04_mmu_new()`. Dependencies: `nv04_mem_*`, `nv04_vmm_new`. Risks/study notes: foundational descriptor for very early hardware.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/nv41.c`
Purpose/role: NV41 MMU descriptor plus init sequence to point hardware at the global page directory, with fallback to NV04 MMU for AGP or disabled PCIe config. Important symbols: `nv41_mmu_init()`, `nv41_mmu`, `nv41_mmu_new()`. Dependencies: `core/option.h`, global `mmu->vmm->pd`, `nv41_vmm_new`. Risks/study notes: init directly dereferences `mmu->vmm->pd->pt[0]`, so global VMM creation from base oneinit is assumed.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/nv44.c`
Purpose/role: NV44 MMU descriptor plus custom init computing PRAMIN-relative PD address. Important symbols: `nv44_mmu_init()`, `nv44_mmu`, `nv44_mmu_new()`. Dependencies: `core/option.h`, `nvkm_memory_addr/size`, `nv44_vmm_new`. Risks/study notes: address math assumes PD memory is 512 KiB aligned and within 512 KiB total; comment calls that out explicitly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/nv50.c`
Purpose/role: NV50 MMU descriptor and 128-entry bank-swizzle kind table. Important symbols: `nv50_mmu_kind()`, `nv50_mmu`, `nv50_mmu_new()`. Dependencies: `nv50_mem_*`, `nv50_vmm_new`. Risks/study notes: invalid kind marker is `0x7f`; table encodes allocator-visible bank-swizzle compatibility, not just GPU PTE bits.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/priv.h`
Purpose/role: private MMU backend contract and page-table cache data structures. Important symbols: `struct nvkm_mmu_func`, `struct nvkm_mmu_pt`, constructor/new prototypes, kind-table helpers, `r535_mmu_new()`. Dependencies: public `subdev/mmu.h`. Risks/study notes: `.mem`, `.vmm`, `.kind`, and optional `.promote_vmm` define the extensibility surface used by all backend descriptors.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/tu102.c`
Purpose/role: TU102 MMU descriptor with compact 16-entry kind table and optional `r535_mmu_new()` path when GSP RM is active. Important symbols: `tu102_mmu_kind()`, `tu102_mmu`, `tu102_mmu_new()`. Dependencies: `core/option.h`, `subdev/gsp.h`, `gf100_mem_*`, `tu102_vmm_new`. Risks/study notes: kind space is much smaller/simpler than GF100/GM200 tables; constructor behavior bifurcates on GSP.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/umem.c`
Purpose/role: user-facing memory object wrapper exposing MMU allocations to clients and supporting host VA or BAR1 IO mapping/unmapping. Important symbols: `nvkm_umem_search()`, `nvkm_umem_{map,unmap,new,dtor}`, `nvkm_object_func nvkm_umem`. Dependencies: client/object core, `core/memory.h`, BAR helpers, `nvkm_mem_map_host()`, MMU backend `.mem.umap`. Risks/study notes: mapping semantics differ by memory type; VRAM/kind mappings use IO handles while host mappings can return direct VA, and `ERR_PTR(-ENODEV)` BAR conventions from older backends must be handled carefully.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/umem.h`
Purpose/role: private definition of `struct nvkm_umem`. Important symbols: stores MMU pointer, type bits, mappability flags, backing `nvkm_memory`, per-client list node, and either BAR VMA or host map pointer. Dependencies: `core/object.h`, `mem.h`. Risks/study notes: unioned `bar/map` field mirrors dual mapping modes exposed by `umem.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/ummu.c`
Purpose/role: user-facing MMU root object exposing heap/type/kind queries and child classes for memory/VMM creation. Important symbols: `nvkm_ummu_{sclass,heap,type,kind,mthd,new}`, `nvkm_object_func nvkm_ummu`. Dependencies: `umem.h`, `uvmm.h`, NVIF `if0008.h`, MMU type/heap arrays populated in `base.c`. Risks/study notes: this is the discovery/API bridge; output counts and flags are derived from runtime backend capability setup.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/ummu.h`
Purpose/role: private declaration of `struct nvkm_ummu` and constructor prototype. Important symbols: `nvkm_ummu()` macro, `nvkm_ummu_new()`. Dependencies: `core/object.h`, `priv.h`. Risks/study notes: minimal scaffolding header.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/uvmm.c`
Purpose/role: user-facing VMM object implementing address-space allocation, map/unmap, PFN operations, sparse/raw managed ranges, and page enumeration. Important symbols: `nvkm_uvmm_search()`, method handlers for `GET/PUT/MAP/UNMAP/PFNMAP/PFNCLR/RAW/PAGE`, raw helpers (`_raw_get/_put/_map/_unmap/_sparse`), `nvkm_uvmm_new()`. Dependencies: client/object core, `core/memory.h`, `nvkm_umem_search()`, VMM internals from `vmm.c`, NVIF `if000c.h`. Risks/study notes: locking and VMA state transitions are subtle; managed/raw modes intentionally restrict operations in client-managed ranges.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/uvmm.h`
Purpose/role: private definition of `struct nvkm_uvmm`. Important symbols: object header plus referenced `nvkm_vmm *`. Dependencies: `core/object.h`, `vmm.h`. Risks/study notes: simple wrapper used by `uvmm.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmm.c`
Purpose/role: generic virtual memory manager core: page-table tree allocation/refcounting, sparse handling, mapping/unmapping, PFN mapping, VMA split/merge/free-tree management, bootstrap, and lifetime control. Important symbols: `nvkm_vmm_iter()` depth-first PT walker, PT helpers (`nvkm_vmm_pt_new/del`, ref/unref helpers), VMA helpers (`nvkm_vma_new/tail`, node search/split/merge), high-level APIs (`nvkm_vmm_get/put/map/unmap/pfn_map/pfn_unmap/raw_*`, `nvkm_vmm_boot`, `nvkm_vmm_new`). Dependencies: `vmm.h`, `subdev/fb.h`, MMU PT cache APIs, many backend `desc->func` callbacks. Risks/study notes: this is the most complex file in the subset; correctness depends on refcount symmetry, sparse/LPT-SPT interactions, managed-range rules, and synchronized use of `mutex.vmm/ref/map`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmm.h`
Purpose/role: private VMM type system and backend contract. Important symbols: `struct nvkm_vmm_pt`, `union nvkm_pte_tracker`, `struct nvkm_vmm_desc_func`, `struct nvkm_vmm_desc`, `struct nvkm_vmm_page`, `struct nvkm_vmm_func`, PFN bit macros, helper prototypes, and debug/map-iteration macros. Dependencies: `priv.h`, `core/memory.h`. Risks/study notes: this header defines the ABI between `vmm.c` and all hardware-specific `vmm*.c` backends; dual-PT (`SPT/LPT`) semantics and PFN helpers are especially important for later generations.
