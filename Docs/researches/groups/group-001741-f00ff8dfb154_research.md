## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf108.c`
- Purpose: GF108-specific GR context recipe. Most of the file is declarative register init data (`gf100_gr_init` arrays and `gf100_gr_pack` pack lists) plus a `gf100_grctx_func` vtable that selects GF108 sizing and hooks.
- Important symbols: `gf108_grctx_init_icmd_0` is the long internal-command register script; `gf108_grctx_init_9097_0` and `gf108_grctx_init_9197_0` are class/method state blocks; `gf108_grctx_generate_attrib()` allocates per-TPC beta/alpha regions using `TPC_UNIT(..., 0x500)` and patches `0x405830` / `0x4064c4`; `gf108_grctx_generate_unkn()` sets a fixed set of mask bits on live hardware.
- Dependencies: Pulls shared helpers and table fragments from `ctxgf100.h`, including `gf100_grctx_generate_*`, `gf100_grctx_init_*`, `gf104_grctx_init_*`, `TPC_UNIT`, `gf100_grctx_patch_wr32`, and `nvkm_mask`.
- Integration role: Serves as the chipset-specific binding layer for GF108, mixing local tables with shared GF100/GF104 blocks and exporting `gf108_grctx` for the rest of Nouveau GR setup.
- Risks and study notes: Almost all behavior is encoded as magic register/value tables, so review is mostly comparative. The interesting logic is the per-TPC attribute layout and the hardcoded “unknown” register masks; both are sensitive to topology (`gpc_nr`, `tpc_nr[]`, `tpc_total`) and easy to break if sizing constants change.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf110.c`
- Purpose: GF110 variant of the GF100-family context generator, mostly reusing GF108/GF100 data with a few method/setup differences.
- Important symbols: `gf110_grctx_init_icmd_0` is another large internal-command table; `gf110_grctx_init_9197_0` and `gf110_grctx_init_9297_0` provide additional method-class state; `gf110_grctx_init_setup_0` changes setup defaults such as `0x418830` and `0x4188fc`; `gf110_grctx` is the exported dispatch table.
- Dependencies: Reuses `gf108_grctx_init_9097_0`, shared `gf100_grctx_init_902d_0` / `9039_0` / `90c0_0`, and shared GF100 generators for main, unknown setup, bundle, pagepool, attrib, SM IDs, TPC numbering, ROP mapping, and alpha/beta tables.
- Integration role: Thin specialization layer for GF110. Relative to GF108 it swaps in different method packs and a different GPC setup pack while leaning more heavily on shared GF100 runtime helpers.
- Risks and study notes: This file is highly copy-driven; drift against nearby GF108/GF119 variants is the main maintenance hazard. One visible oddity is that `gf110_grctx` does not explicitly initialize `alpha_nr` / `alpha_nr_max` the way adjacent chipsets do, so that initializer is worth cross-checking against `struct gf100_grctx_func` layout and defaults.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf117.c`
- Purpose: GF117 introduces a more PPC-aware layout. The file defines hub/GPC/TPC/PPC register packs and custom runtime logic for distribution, ROP/tile mapping, and attribute placement.
- Important symbols: `gf117_grctx_generate_dist_skip_table()` zeros the `0x4064d0` skip-table block; `gf117_grctx_generate_rop_mapping()` packs `gr->tile[]` into three register domains (`0x418b*`, `0x41bf*`, `0x4078*`); `gf117_grctx_generate_attrib()` allocates alpha/beta storage per PPC using `ppc_tpc_nr[][]` and `ppc_mask[]`; `gf117_grctx` selects larger alpha sizing (`0x7ff` / `0x324`).
- Dependencies: Reuses visible blocks from `gf119` (`fe`, `be`, `prop`, `gpc_unk_1`, `crstr`, `sm`), `gf108_grctx_init_gpm_0`, and shared GF100/GK104 helpers/macros such as `PPC_UNIT`, `gf100_grctx_patch_wr32`, `nvkm_wr32`, and `gk104_grctx_generate_unkn`.
- Integration role: This is the first visible file where PPC topology materially changes context programming, and later Kepler/Maxwell/Pascal code reuses its PPC-oriented attribute and ROP-mapping routines.
- Risks and study notes: The modulo/shift math in `gf117_grctx_generate_rop_mapping()` and the PPC loop in `gf117_grctx_generate_attrib()` are the real logic. They depend on accurate `tpc_total`, `screen_tile_row_offset`, `ppc_mask`, and per-PPC TPC counts.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgf119.c`
- Purpose: GF119 is another table-heavy chipset binding, but it also exports several reusable init blocks that later GF117/GK104/GK110 code imports.
- Important symbols: `gf119_grctx_init_icmd_0` expands some ranges compared with GF110; `gf119_grctx_init_90c0_0` is a custom method block; `gf119_grctx_init_fe_0`, `*_prop_0`, `*_gpc_unk_1`, `*_crstr_0`, and `*_sm_0` are reusable register tables; `gf119_grctx` reuses `gf108_grctx_generate_attrib()`.
- Dependencies: Depends on `ctxgf100.h` shared helpers and on tables from `gf108` and `gf110`; later files in this manifest depend back on the reusable `gf119_*` init blocks defined here.
- Integration role: Acts both as a chipset implementation and as a library of mid-generation table fragments for later chips.
- Risks and study notes: The main maintenance issue is transitive reuse: changing a `gf119_grctx_init_*` table may affect `gf117`, `gk104`, and `gk110`. Review should treat exported const tables as shared ABI-like data within the driver.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk104.c`
- Purpose: GK104 is a major step up in complexity. It defines extensive register packs and several new runtime hooks for bundle/pagepool programming, LTC patching, alpha/beta table generation, and topology reporting.
- Important symbols: `gk104_grctx_generate_patch_ltc()` snapshots `0x17e91c/0x17e920` into the context image; `gk104_grctx_generate_bundle()` extends the shared bundle setup by programming `0x4064c8`; `gk104_grctx_generate_pagepool()` sets `0x4064cc`; `gk104_grctx_generate_alpha_beta_tables()` builds per-distribution masks into `0x406800` / `0x406c00`; `gk104_grctx` increases bundle size to `0x3000` and alpha size to `0x648`.
- Dependencies: Reuses many visible blocks from `gf119`, `gf117`, and shared GF100 helpers. Includes `<subdev/fb.h>` and `<subdev/mc.h>` for lower-level device/MMIO interactions.
- Integration role: Base implementation for later GK110/GK208 and several post-Kepler descendants. Its runtime helpers become the common path for bundle, pagepool, topology, and alpha/beta distribution.
- Risks and study notes: `gk104_grctx_generate_r418800()` is explicitly disabled with `if (0)`, documenting unresolved hardware behavior. The alpha/beta table generator is the key algorithmic part and worth tracing carefully because it mixes per-GPC, per-PPC, and per-TPC masks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk110.c`
- Purpose: GK110 adapts GK104-style context generation with new FE/PRI/CWD/PD/BE/TPC/PPC defaults and a few extra live-register hooks.
- Important symbols: `gk110_grctx_init_icmd_0` and `gk110_grctx_init_a197_0` are the major table payloads; `gk110_grctx_generate_r419eb0()` sets bit `0x1000` in `0x419eb0`; `gk110_grctx_generate_r419f78()` clears bit 3 of `0x419f78`; `gk110_grctx` bumps `bundle_token_limit` to `0x7c0`.
- Dependencies: Reuses `gk104` bundle/pagepool/LTC/alpha-beta/GPC-TPC helpers, `gf117` attribute and ROP mapping helpers, and a mix of `gf119`, `gk104`, and local init blocks.
- Integration role: Main GK110 family binding. It preserves the GK104 execution model but swaps in GK110 register defaults and extra post-init register pokes.
- Risks and study notes: The init tables are dense and opaque; the differentiators are the extra hooks and the changed constants in PD/SM state. Later `gk110b` depends on many of these tables unchanged.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk110b.c`
- Purpose: Minimal GK110B specialization.
- Important symbols: `gk110b_grctx_init_sm_0` replaces only the SM register defaults; `gk110b_grctx_pack_tpc` swaps that SM block into the otherwise GK110 TPC sequence; `gk110b_grctx` lowers `bundle_token_limit` to `0x600`.
- Dependencies: Entirely built from `gk110`, `gk104`, `gf117`, and shared GF100 helpers.
- Integration role: Thin derivative that says “use GK110 everywhere except SM init and one token-limit constant.”
- Risks and study notes: Since the file is so small, correctness hinges on inherited behavior. Any change in shared GK110 packs or GK104 runtime helpers will directly affect GK110B.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk208.c`
- Purpose: GK208 is another late-Kepler derivative with its own register tables but mostly inherited runtime behavior.
- Important symbols: Large local table set for `icmd`, `fe`, `ds`, `pd`, `rstr2d`, `be`, `prop`, `gpc_unk_1`, `setup`, `crstr`, `gpm`, `tex`, `sm`, and `cbm`; `gk208_grctx` selects a much smaller `bundle_min_gpm_fifo_depth` (`0xc2`) and `bundle_token_limit` (`0x200`).
- Dependencies: Reuses `gk110_grctx_pack_mthd`, `gk110` PRI/CWD/GPC unknown table, `gk104` SCC/PES helpers, `gf117` attribute and ROP mapping helpers, and GK104 runtime hooks.
- Integration role: Primarily a data-selection file for GK208-specific register defaults while staying on the GK104/GK110 runtime model.
- Risks and study notes: No custom runtime functions appear here, so review should focus on table differences: DS/PD/BE/SM/CBM values and the smaller bundle tuning constants are the visible hardware-specific pieces.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgk20a.c`
- Purpose: GK20A overrides the main context-generation sequence instead of supplying register tables.
- Important symbols: `gk20a_grctx_generate_main()` performs MMIO setup, saves/restores idle timeout (`0x404154`), calls shared attrib/unkn/floorsweep helpers, clears `0x4064d0..`, writes `0x405b00`, sets bit `0x08000000` in `0x5044b0`, then loads methods/icmd/pagepool/bundle; `gk20a_grctx` only provides hook bindings and sizing constants.
- Dependencies: Uses `ctxgf100.h`, `gf100.h`, `gk104_grctx_generate_unkn`, `gk104_grctx_generate_bundle`, `gk104_grctx_generate_pagepool`, `gf117_grctx_generate_attrib`, `gf117_grctx_generate_rop_mapping`, and `gk104_grctx_generate_alpha_beta_tables`.
- Integration role: Special-case Tegra-style bring-up path with a custom sequencing function, not a new table pack set.
- Risks and study notes: This path duplicates some logic seen later in `gm20b_grctx_generate_main()`. Because it bypasses visible hub/gpc/tpc pack assembly, its correctness depends heavily on external state and shared helper side effects.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm107.c`
- Purpose: First Maxwell-style full implementation. It changes both the static register tables and the runtime memory layout for bundles, pagepool, attrib CB, and per-PPC attribute state.
- Important symbols: `gm107_grctx_generate_bundle()` writes bundle state directly to `0x408004/08` and `0x418e24/28`; `gm107_grctx_generate_pagepool()` sets `0x418e30`; `gm107_grctx_generate_attrib()` uses a PPC-oriented layout with extra per-PPC bookkeeping in `0x418ea0 + n*4`; `gm107_grctx_generate_attrib_cb()` additionally patches `0x419c2c`; `gm107_grctx_generate_sm_id()` programs SM IDs into three register spaces.
- Dependencies: Reuses visible pieces from `gk208`, `gk110`, `gk104`, and `gf117`, along with shared GF100 helpers/macros like `PPC_UNIT`, `TPC_UNIT`, and `gf100_grctx_patch_wr32`.
- Integration role: New baseline for later Maxwell/Pascal/Volta helper reuse. Many later files inherit its bundle/pagepool/attrib/SM-ID behavior.
- Risks and study notes: The sizing constants are much larger (`attrib_nr_max=0xff0`, `alpha_nr_max=0x1800`) and the offset math changes from earlier generations. This is a high-value file for understanding the modern attribute buffer layout.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm200.c`
- Purpose: Hook-only GM200 layer that adjusts Maxwell-generation runtime programming without redefining table packs.
- Important symbols: `gm200_grctx_generate_smid_config()` emits packed SM-to-(GPC,TPC) mappings into `0x405b60` and `0x405ba0`; `gm200_grctx_generate_tpc_mask()` writes the GPC/TPC presence mask to `0x4041c4`; `gm200_grctx_generate_dist_skip_table()` computes per-GPC PPC skip masks rather than zeroing them; `gm200_grctx_generate_r418e94()` and `gm200_grctx_generate_r419a3c()` program additional live registers.
- Dependencies: Builds entirely on `gk104_grctx_generate_unkn`, `gm107_grctx_generate_bundle/pagepool/attrib/attrib_cb/sm_id`, and `gf117_grctx_generate_rop_mapping`.
- Integration role: Supplies the common runtime deltas used by Pascal and Volta descendants.
- Risks and study notes: The interesting part is the topology math around `ppc_tpc_min`, `ppc_tpc_nr`, and `ppc_tpc_mask`. There is no local table data, so bugs here affect every later user of these helper hooks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgm20b.c`
- Purpose: Another custom-main variant, similar in shape to GK20A but using GM200-style SM/TPC configuration.
- Important symbols: `gm20b_grctx_generate_main()` handles idle timeout suppression, shared attrib/unkn/floorsweep setup, zeroes `0x4064d0..`, writes `0x405b00`, copies `0x410108|0x80000000` into `0x408908`, computes and writes `0x4041c4`, and calls `gm200_grctx_generate_smid_config()`.
- Dependencies: Uses `gk104_grctx_generate_unkn`, `gm107_grctx_generate_bundle/pagepool/attrib/attrib_cb/sm_id`, `gf117_grctx_generate_rop_mapping`, and `gm200_grctx_generate_smid_config`.
- Integration role: Tegra-style streamlined bring-up path for GM20B with no visible table packs, just the sequencing logic and a compact vtable.
- Risks and study notes: Like GK20A, this duplicates sequencing logic rather than composing more granular hooks. That makes it easy for behavior to drift from the generic `gf100_grctx_generate_main()` path.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp100.c`
- Purpose: Pascal base runtime hooks. It changes pagepool placement, attrib layout, attrib-CB sizing, and SM-ID distribution packing.
- Important symbols: `gp100_grctx_generate_pagepool()` patches `0x40800c/10` and `0x419004/08`; `gp100_grctx_generate_attrib()` uses separate alpha and attrib registers (`0x40585c`, `0x405830`) and allocates per-PPC attrib storage using `ppc_tpc_max`; `gp100_grctx_generate_attrib_cb_size()` computes a 128-byte-aligned CB size from total alpha storage plus per-PPC attrib blocks; `gp100_grctx_generate_smid_config()` changes the GPC mapping layout to groups of four TPCs.
- Dependencies: Reuses `gm107_grctx_generate_bundle`, `gm107_grctx_generate_attrib_cb`, `gm107_grctx_generate_sm_id`, `gm200` skip-table/TPC-mask/R406500/R419A3C helpers, and `gk104_grctx_generate_gpc_tpc_nr`.
- Integration role: Core Pascal runtime base reused directly by GP102/GP104/GP107.
- Risks and study notes: The switch from per-active-PPC sizing to `ppc_tpc_max` sizing is the key semantic change. The CB sizing helper is also critical because later Pascal parts reuse it unchanged.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp102.c`
- Purpose: GP102 extends GP100 with a distinct `gfxp` region and one extra BE register hook.
- Important symbols: `gp102_grctx_generate_attrib()` introduces `gfxp_nr` and uses it for the `o + 0xc0` allocation size while writing regular attrib size through a GPC register (`0xc44 + ppc*4`); `gp102_grctx_generate_attrib_cb_size()` sizes the CB from alpha plus `gfxp_nr * ppc_nr * ppc_tpc_max`; `gp102_grctx_generate_r408840()` clears low bits in `0x408840`.
- Dependencies: Reuses `gp100_grctx_generate_pagepool`, `gp100_grctx_generate_attrib_cb`, `gp100_grctx_generate_smid_config`, plus GM107/GM200/GK104/GF117 helpers.
- Integration role: First visible Pascal variant where graphics-private (`gfxp`) storage is explicit in the vtable and allocation logic.
- Risks and study notes: The distinction between `attrib_nr` bookkeeping and `gfxp_nr` storage is easy to miss. Reviewers should track `bs`, `gs`, and the two register targets (`o + 0xc0` vs `GPC_UNIT(...0xc44...)`) separately.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp104.c`
- Purpose: GP104 is a pure constant-selection wrapper around existing Pascal helpers.
- Important symbols: Only `gp104_grctx` exists. It matches GP102’s helper set and sizing (`attrib_nr_max=0x4b0`, `attrib_nr=0x320`, `gfxp_nr=0xba8`) but omits the GP102-specific `r408840` hook.
- Dependencies: Entirely inherited from `gk104`, `gm107`, `gm200`, `gp100`, and `gp102`.
- Integration role: Chipset binding with no local algorithms or table data.
- Risks and study notes: Because there is no local logic, the notable information is the chosen constants and omitted hooks. Any mismatch between GP104 hardware and GP102 helper assumptions would be invisible in this file.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgp107.c`
- Purpose: GP107 is another constant-only Pascal derivative, but with different capacity numbers.
- Important symbols: `gp107_grctx` lowers `bundle_token_limit` to `0x300` and changes sizing aggressively: `attrib_nr_max=0x15de`, `attrib_nr=0x540`, `gfxp_nr=0xe94`.
- Dependencies: Same helper mix as GP104: `gm107` bundle/attrib-CB/SM-ID, `gp100` pagepool/SMID config, `gp102` attrib sizing/placement, `gm200` topology helpers, `gf117` ROP mapping.
- Integration role: Tuning-only wrapper for a smaller Pascal derivative.
- Risks and study notes: The file’s whole meaning is in its numbers. Those constants are opaque and should be compared against hardware limits or traces before any refactor.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxgv100.c`
- Purpose: Volta-era runtime implementation with VEID-specific bundle init data, new ROP mapping logic, and non-PES-aware SM-ID programming.
- Important symbols: `gv100_grctx_pack_sw_veid_bundle_init` is a dedicated per-VEID init script with 64-way stride; `gv100_grctx_generate_attrib()` follows the GP102-style `gfxp` layout; `gv100_grctx_generate_attrib_cb()` moves CB control to `0x419e00/04`; `gv100_grctx_generate_rop_mapping()` generalizes tile packing to `ceil(gpc_nr * tpc_nr / 6)` registers and fills `0x41bfb0+`; `gv100_grctx_generate_sm_id()` remaps TPC via `gv100_gr_nonpes_aware_tpc()`.
- Dependencies: Reuses `gm107` bundle and attrib-CB base helper, `gp102_grctx_generate_attrib_cb_size`, `gm200` skip-table/R406500/R419A3C, `gp100_grctx_generate_pagepool` and SMID config, and `gk104_grctx_generate_gpc_tpc_nr`.
- Integration role: New high-end architecture base with extra control hooks `unkn88c` and `r400088` and a VEID bundle-init pack not present in earlier files.
- Risks and study notes: The tile/ROP mapping algorithm changes materially from GF117’s modulo scheme. The extra readbacks in `gv100_grctx_unkn88c()` suggest posted-write sensitivity on those registers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv40.c`
- Purpose: Legacy NV40 context-program generator. Instead of `gf100_grctx_func` packs, it emits a small microcode program plus a context-value image for save/restore.
- Important symbols: `nv40_gr_vs_count()` derives vertex-shader count from `chipset`; `nv40_gr_construct_general()`, `*_state3d()`, and `nv40_gr_construct_shader()` emit register blocks and defaults; `nv40_grctx_generate()` builds the control-flow program using labels like `cp_setup_load`, `cp_swap_state`, and `cp_exit`; `nv40_grctx_fill()` materializes values into a GPU object; `nv40_grctx_init()` uploads the generated microcode to `0x400328`.
- Dependencies: Uses opcode/flag helpers from `ctxnv40.h`, chipset tests from `nv40.h`, `nvkm_wr32` / `nvkm_wo32`, and kernel allocation (`kmalloc`, `kfree`).
- Integration role: Separate older implementation path for NV40-class hardware, predating the later table-driven GF100+ structure.
- Risks and study notes: The file openly documents uncertainty relative to NVIDIA’s original context programs. Hardcoded offsets, large chipset-specific branches, and manual microcode generation make it fragile but also self-contained.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv40.h`
- Purpose: Support header for NV40 context-program generation.
- Important symbols: `struct nvkm_grctx` holds either program-generation or value-fill state; `cp_out()`, `cp_lsr()`, `cp_ctx()`, `cp_name()`, `_cp_bra()`, `_cp_wait()`, `_cp_set()`, `cp_pos()`, and `gr_def()` are the small DSL used by `ctxnv40.c`.
- Dependencies: Relies on opcode/flag macros defined before inclusion in `ctxnv40.c`, on `nvkm_wo32`, and on `BUG_ON`.
- Integration role: Encapsulates the instruction encoding and context-value cursor management so `ctxnv40.c` can describe the microcode declaratively.
- Risks and study notes: The helpers are mode-sensitive and silently no-op in the wrong mode. `cp_name()` backpatches unresolved branches through a 32-entry label table, and `cp_ctx()` assumes the 0x00400000 register base and the NV40 context instruction format.
