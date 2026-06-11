## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgf100.c`
- Purpose: baseline Fermi/Kepler-style VMM implementation for GF100-class MMUs: PTE/PDE encoding, flush/invalidate, map validation, join/new helpers.
- Important symbols: `gf100_vmm_pgt_*` map/unmap page tables; `gf100_vmm_pgd_pde` emits dual-half PDEs; `gf100_vmm_valid` parses `if900d` map args, aperture/kind/compression state into `map->type/ctag/next`; `gf100_vmm_16` and `_17` select 64KiB vs 128KiB big-page layouts; `gf100_vmm_new_()` chooses func by `fb->page`.
- Dependencies: `vmm.h` iterator/macros, `nvkm_memory_target()`, LTC tag allocation/clear, FB page-size probe, timer/MMU mutex and register access, `nvif_unpack()` ABI structs.
- Integration role: common implementation reused directly or by composition in `gk104`, `gm200`, `gp100` descendants; exports shared helpers like `gf100_vmm_pgt_unmap`, `gf100_vmm_aper`, `gf100_vmm_part`, `gf100_vmm_join_`.
- Risks: lots of bitfield packing is generation-specific; compression handling mutates `map->type/ctag/next` in-place and depends on sparse capability heuristics (`gm20x` test); invalidate uses magic MMU registers and timeouts with minimal recovery.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgh100.c`
- Purpose: Hopper GH100 VMM backend using “VER3” MMU formats with 64-bit PTEs and 128-bit dual PDEs.
- Important symbols: `gh100_vmm_pgt_pte`, `gh100_vmm_pd0_pte` use `NV_MMU_VER3_*__SIZE`; `gh100_vmm_pde()` converts memory target to VER3 aperture/PCF; `gh100_vmm_valid()` computes VER3 PTE `PCF` from `ro/priv/vol`; `gh100_vmm_desc_{spt,lpt,pd0,pd1}` define mixed 64/128-bit table levels.
- Dependencies: `nvhw/drf.h` and GH100 MMU register/field headers, shared helpers from `gf100/gp100/gv100/tu102`.
- Integration role: plugs into generic `gp100_vmm_new_()` flow but overrides mapping format via `.valid2`, `.page` hierarchy, and TU102-style flush.
- Risks: this file intentionally stops handling compression (`comp` arg unused in `gh100_vmm_valid`); sparse/invalid encodings rely entirely on new VER3 constants; table depth is long and easy to mismatch when auditing address-bit coverage.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgk104.c`
- Purpose: GK104-class VMM specialization mostly reusing GF100 code, with custom large-page-table invalid encoding.
- Important symbols: `gk104_vmm_lpt_invalid()` writes `VALID_FALSE + PRIV` to suppress subordinate SPTEs; descriptor arrays swap this into big-page layouts; `gk104_vmm_{16,17}` are thin wrappers over GF100 behavior.
- Dependencies: shared GF100 symbols (`gf100_vmm_*`) from same subsystem.
- Integration role: minimal delta layer between GF100 and later Maxwell descendants; exported descriptor arrays are reused by Tegra `gk20a`.
- Risks: semantics of “invalid” vs “sparse” are hardware-defined and only documented in comments; almost all behavior is inherited, so bugs may actually live in shared GF100 code.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgk20a.c`
- Purpose: Tegra GK20A VMM variant with a restricted aperture model.
- Important symbols: `gk20a_vmm_aper()` only accepts `NVKM_MEM_TARGET_NCOH`; `gk20a_vmm_{16,17}` reuse GK104 descriptors but expose `NVKM_VMM_PAGE_xxHC/xxHx` capability masks; `gk20a_vmm_new()` delegates to `gf100_vmm_new_()`.
- Dependencies: `core/memory.h` for target enums plus GF100/GK104 shared VMM helpers.
- Integration role: adapts desktop-style VMM tables to Tegra memory topology by constraining valid targets rather than changing mapping logic.
- Risks: any host/VRAM target passed into `gf100_vmm_valid()` will fail through the aperture callback; capability mask changes matter for callers choosing compressible/page types.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgm200.c`
- Purpose: Maxwell GM200 VMM layer adding sparse encodings and runtime big-page selection.
- Important symbols: `gm200_vmm_pgt_sparse()` and `gm200_vmm_pgd_sparse()` mark sparse PTE/PDEs with `VOL`/`VOL_BIG`; `gm200_vmm_join_()` sets bit 11 when using 64KiB big pages; `gm200_vmm_new_()` parses `ifb00d` args and picks 16- or 17-bit big-page funcs.
- Dependencies: shared GF100/GK104 helpers, `nvif_unpack()` ABI for `gm200_vmm_v0`.
- Integration role: bridge generation between GF100 mapping format and Pascal/Turing descendants; exported descriptor arrays are reused by `gm20b`.
- Risks: constructor behavior differs between `*_new()` and `*_new_fixed()`; sparse semantics are distinct from invalid semantics; page-layout choice becomes ABI-visible through `bigpage`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgm20b.c`
- Purpose: Tegra GM20B VMM variant reusing GM200 sparse/layout logic but Tegra-only apertures.
- Important symbols: `gm20b_vmm_{16,17}` swap `.aper = gk20a_vmm_aper` and narrower page capability masks (`SxHC/SxHx`); `gm20b_vmm_new[_fixed]()` mirror GM200 constructors.
- Dependencies: GM200 descriptors/join path plus GK20A aperture callback.
- Integration role: generation glue for Tegra Maxwell using desktop table formats with non-desktop memory policy.
- Risks: same split-constructor behavior as GM200; inherits compression validation from GF100 even though target space is constrained.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgp100.c`
- Purpose: Pascal-era VMM backend with new PTE/PDE bit layout, optional PFN-backed mappings, compression-line handling, and fault replay/cancel methods.
- Important symbols: `gp100_vmm_pgt_*` and `gp100_vmm_pd0_*` handle 64-bit PTEs and 128-bit PDE pairs; `*_pfn`, `*_pfn_clear`, `*_pfn_unmap` DMA-map host PFNs into GPU-visible entries; `gp100_vmm_valid()` parses `ifc00d` args, supports optional `.valid2`; `gp100_vmm_mthd()` exposes replay/cancel VMM methods.
- Dependencies: kernel DMA API, GR context-switch helpers, GSP-RM detection, FB/timer/gr headers, `nvif_unpack()` ABI structs.
- Integration role: major shared base for `gv100`, `tu102`, `gh100`, and `gp10b`; introduces replay state stored in `vmm->replay`.
- Risks: PFN paths do DMA mapping/unmapping directly from page-table updates, so stale valid bits leak DMA mappings; compression behavior changes when GSP-RM is absent; fault cancel relies on matching GR context instance encoding exactly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgp10b.c`
- Purpose: GP10B/Tegra Pascal VMM specialization.
- Important symbols: `gp10b_vmm` reuses GP100 logic but switches to `gk20a_vmm_aper` and Tegra page capability masks (`SxHx` everywhere); `gp10b_vmm_new()` delegates to `gp100_vmm_new_()`.
- Dependencies: GP100 shared implementation and GK20A aperture rules.
- Integration role: thin policy layer adapting Pascal table formats to Tegra memory.
- Risks: PFN/replay/method support is inherited wholesale; only aperture and capability masks differ, so platform mismatches are easy to miss.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmgv100.c`
- Purpose: Volta GV100 VMM variant mostly reusing GP100 logic but expanding join programming.
- Important symbols: `gv100_vmm_join()` first runs `gp100_vmm_join()`, then mirrors page-directory base/mask data into a 64-entry structure at `0x2a0..0x2a8`; `gv100_vmm` keeps GP100 validity/flush/methods.
- Dependencies: GP100 join path and VMM descriptors.
- Integration role: upgrades instance-memory programming for Volta hardware while preserving Pascal-style map formats.
- Risks: join writes a hard-coded 64-slot table with only bit 0 enabled in `mask`; any undocumented slot semantics are opaque from this file alone.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmmcp77.c`
- Purpose: MCP77 chooses the older NV50 VMM engine with a 512MiB page block.
- Important symbols: `mcp77_vmm` points at `nv50_vmm_*` handlers and sets `.page_block = 1 << 29`; `mcp77_vmm_new()` uses `nv04_vmm_new_()`.
- Dependencies: NV50 VMM implementation.
- Integration role: chipset-specific constructor only; no custom mapping logic.
- Risks: all behavior is inherited, so this file mainly encodes chipset binding and capability mask choice.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv04.c`
- Purpose: earliest NV04-style host-only VMM with 32-bit PTEs.
- Important symbols: `nv04_vmm_pgt_pte()` writes `PRESENT|RW` entries at `8 + ptei*4`; `nv04_vmm_valid()` only accepts versionless `if000d` args; `nv04_vmm_new()` initializes PD header words (`PCI, RW, PT, !LN`) and limit.
- Dependencies: `nvif/unpack.h`, generic `nvkm_vmm_new_()`, `vmm.h` iterator macros.
- Integration role: foundational constructor for legacy VMMs and reused by later NV4x/NV50 constructors.
- Risks: hard-coded `PAGE_SHIFT == 12` fast path; almost no argument validation beyond version check; legacy PD header layout is magic-number driven.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv41.c`
- Purpose: NV41 variant with a different 32-bit PTE encoding and explicit MMU flush register sequence.
- Important symbols: `nv41_vmm_pgt_pte()` shifts addresses by 7 and increments by `0x20`; `nv41_vmm_flush()` toggles `0x100810` under the MMU mutex until completion.
- Dependencies: `subdev/timer.h` for timeout loop, legacy NV04 validation/new path.
- Integration role: legacy chipset specialization where only entry format and flush mechanism differ.
- Risks: register protocol is entirely magic constants; no error logging on timeout path.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv44.c`
- Purpose: NV44 compressed page-table packing backend where four logical PTEs are bit-packed across four 32-bit words, plus dummy-page support for unmapped entries.
- Important symbols: `nv44_vmm_pgt_fill()` patches subword fields for partial groups; `nv44_vmm_pgt_{pte,dma,unmap}` optimize aligned groups of four; `nv44_vmm_new()` allocates `vmm->nullp/null` dummy pages.
- Dependencies: DMA coherent allocation, timer register flush, legacy NV04 validation/new path.
- Integration role: special-case MMU format for this generation only.
- Risks: partial-group updates depend on read-modify-write of existing packed words; `while (ptes > 4)` in unmap is asymmetric with `>= 4` elsewhere and worth scrutiny; dummy-page allocation failure degrades behavior but only logs a warning.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmnv50.c`
- Purpose: NV50-era 64-bit VMM with block-sized PTE encoding, compression tag support, multi-engine TLB invalidation, and join-list replication to instance memory.
- Important symbols: `nv50_vmm_pgt_pte()` chooses largest aligned block size via `log2blk`; `nv50_vmm_pde()` encodes PGT type/size/aperture; `nv50_vmm_valid()` parses `if500d` args including `comp`; `nv50_vmm_join()/part()` manage `struct nvkm_vmm_join` list for all bound instances.
- Dependencies: FB RAM state (`ram->stolen`), GR TLB flush helper, LTC/compression tags, generic VMM list/mutex machinery.
- Integration role: base implementation for late pre-Fermi chips and reused by MCP77; establishes join-list model unlike later single-instance join programming.
- Risks: compression mutates entry stride via `map->next |= map->ctag`; join list is updated live from PDE callbacks and can fail mid-sync; engine-to-invalidate-ID mapping is hard-coded and partial.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/vmmtu102.c`
- Purpose: Turing TU102 VMM specialization mainly replacing the flush path.
- Important symbols: `tu102_vmm_flush()` programs BAR2 PDB into `0xb830a0/0xb830a4`, writes invalidate command to `0xb830b0`, and optionally forces `ALL PDB` when BAR is referenced; `tu102_vmm` otherwise reuses GV100/GP100 pieces.
- Dependencies: timer wait helper, GV100 join path, GP100 descriptors/methods.
- Integration role: flush-policy adapter for Turing and reused by GH100 via function pointer.
- Risks: comment marks `ALL PDB` as a hack; behavior depends on `vmm->rm.bar2_pdb` being prepopulated elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/Kbuild`
- Purpose: build manifest for MXM support.
- Important symbols: `nvkm-y += ...` includes `base.o`, `mxms.o`, and `nv50.o`.
- Dependencies: Kbuild object aggregation only.
- Integration role: ensures MXM discovery/parsing and NV50-specific DCB sanitization are linked.
- Risks: no conditional compilation here; feature gating happens inside sources via ACPI/WMI `#if`s.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/base.c`
- Purpose: MXM subsystem constructor and shadow-ROM/ACPI/WMI retrieval of MXMS tables.
- Important symbols: `mxm_shadow_rom_fetch()`, `mxm_shadow_rom()`, optional `mxm_shadow_dsm()` and `mxm_shadow_wmi()`; `_mxm_shadow[]` orders probe methods; `nvkm_mxm_new_()` reads VBIOS MXM table, loads MXMS, validates it, and sets `MXM_SANITISE_DCB` based on `NvMXMDCB`.
- Dependencies: BIOS MXM/DDC helpers, I2C bus lookup, ACPI DSM/WMI APIs, `mxms_valid()/foreach()`.
- Integration role: common MXM discovery stage before any board-specific interpretation like DCB sanitization.
- Risks: version handling is firmware-dependent and probe-order sensitive; failed validation silently falls back to “nothing to do” unless compile-time dead code is re-enabled.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/mxms.c`
- Purpose: raw MXMS blob parsing and iteration helpers.
- Important symbols: `mxms_version/headerlen/structlen/checksum/valid`; `mxms_foreach()` walks variable-format descriptors by type/version; `mxms_output_device()` decodes output-device fields into `struct mxms_odev`.
- Dependencies: unaligned little-endian helpers, MXM private state, debug logging.
- Integration role: parser library consumed by MXM discovery and NV50 DCB sanitization.
- Risks: many field decodes use direct casts like `*(u16 *)&mxms_data()[6]` and `*(u32 *)mxms`, which assume permissive alignment on supported architectures; unsupported descriptor types abort iteration immediately.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/mxms.h`
- Purpose: public internal header for MXMS parsing.
- Important symbols: `struct mxms_odev`, parser/validation prototypes, `mxms_foreach()` callback signature.
- Dependencies: `priv.h` for `struct nvkm_mxm`.
- Integration role: shared contract between parser core and MXM consumers.
- Risks: minimal abstraction; callers must know MXMS blob lifetime is owned by `struct nvkm_mxm`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/nv50.c`
- Purpose: NV50-era MXM consumer that reconciles MXMS output-device descriptors with VBIOS DCB entries and connector tables.
- Important symbols: `mxm_match_dcb()` matches/marks ODS entries; `mxm_dcb_sanitise_entry()` disables unmatched outputs, remaps DDC/AUX ports, fixes SOR link and connector type; `mxm_dcb_sanitise()` iterates DCB table; `nv50_mxm_new()` runs base constructor then optional sanitization.
- Dependencies: BIOS DCB/connector/MXM helpers, `mxms_foreach()`, `mxm_sor_map()` and `mxm_ddc_map()`.
- Integration role: the policy layer that turns MXM sideband data into modified board display configuration.
- Risks: mutates VBIOS-resident DCB/connector tables in place; workaround for missing TMDS-on-DP partner entries is heuristic; supports only DCB versions `0x40/0x41`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/priv.h`
- Purpose: MXM private definitions.
- Important symbols: `struct nvkm_mxm` (`subdev`, `action`, `mxms`), `MXM_SANITISE_DCB`, `nvkm_mxm_new_()`.
- Dependencies: public `subdev/mxm.h`.
- Integration role: shared private state for MXM implementation files.
- Risks: `mxms` raw pointer ownership is implicit.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/Kbuild`
- Purpose: build manifest for PCI/AGP/PCIe support across GPU generations.
- Important symbols: object list from `agp.o` through `gh100.o`.
- Dependencies: Kbuild only.
- Integration role: links common PCI core plus per-generation backends.
- Risks: backend selection is elsewhere; this just ensures all implementations are compiled.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/agp.c`
- Purpose: AGP support layer including bridge quirks, preinit reset sequence, mode selection, and MTRR write-combine setup.
- Important symbols: `nvkm_device_agp_quirks[]`; `nvkm_agp_ctor()` reads bridge info and applies `NvAGP`; `nvkm_agp_preinit()` disables AGP/fast writes and resets blocks; `nvkm_agp_init()/fini()/dtor()` manage bridge acquisition and MTRR lifetime.
- Dependencies: Linux AGP backend APIs, config options, PCI IDs, low-level PCI register access via `nvkm_pci_*`.
- Integration role: optional transport setup used by `pci/base.c` when `device->type == NVKM_DEVICE_AGP`.
- Risks: lots of hardware-sequencing assumptions; mode coercion and fast-write disabling are heuristic; compiled out entirely when AGP support is absent.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/agp.h`
- Purpose: AGP interface header with compile-time stubs.
- Important symbols: declarations under `__NVKM_PCI_AGP_H__`; stub inlines return `-ENOSYS` or no-op when AGP is unavailable.
- Dependencies: `priv.h`, kernel config macros.
- Integration role: lets PCI core call AGP hooks unconditionally.
- Risks: behavior changes drastically with config, so callers must tolerate no-op AGP paths.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/base.c`
- Purpose: common PCI subdevice lifecycle, config-space access helpers, MSI enablement, AGP/PCIe initialization, and ROM shadow toggle.
- Important symbols: `nvkm_pci_rd32/wr08/wr32/mask`, `nvkm_pci_rom_shadow()`, `nvkm_pci_new_()` constructor, subdev hooks `oneinit/preinit/init/fini/dtor`.
- Dependencies: AGP hooks, PCIe helpers, core device/pci abstractions, MSI kernel APIs.
- Integration role: all per-generation PCI backends instantiate through `nvkm_pci_new_()` and provide only `struct nvkm_pci_func`.
- Risks: MSI enable defaults are chipset- and endian-dependent; constructor silently disables MSI if backend lacks `msi_rearm`; lifecycle order matters because AGP and PCIe paths are mutually exclusive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/g84.c`
- Purpose: first PCIe tuning backend here, with G84/G86-specific version reporting quirks and link-speed control.
- Important symbols: `g84_pcie_version_supported()` hardcodes version 1; `g84_pcie_{version,set_version,set_cap_speed,cur_speed,max_speed,set_link_speed,set_link}`; `g84_pci_init()` works around EXT_TAG request limits.
- Dependencies: common PCI helpers, PCIe status/cap registers, `nv46_pci_msi_rearm`.
- Integration role: reusable PCIe implementation reused by `g92`, `g94`, and partially by newer families.
- Risks: register semantics are fragile and partly workaround-driven; width parameter to `set_link()` is ignored.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/g92.c`
- Purpose: G92-specific PCIe version capability override on top of G84 behavior.
- Important symbols: `g92_pcie_version_supported()` checks bit `0x200` in config offset `0x460`; `g92_pci_func` otherwise reuses G84 methods.
- Dependencies: G84 helpers.
- Integration role: small capability tweak for later G9x chips.
- Risks: nearly all logic is inherited; version support hinges on one bit probe.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/g94.c`
- Purpose: G94 backend selecting a different MSI rearm method while keeping G84/G92 PCIe logic.
- Important symbols: `g94_pci_func` uses `nv40_pci_msi_rearm` plus G84/G92 PCIe helpers.
- Dependencies: G84/G92 shared routines.
- Integration role: chipset binding only.
- Risks: backend difference is tiny but important: MSI rearm path changes from config-space write via `nv46` to PRI write via `nv40`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/gf100.c`
- Purpose: Fermi PCI backend with different MSI rearm register and PCIe version/cap-speed registers.
- Important symbols: `gf100_pci_msi_rearm()` writes `0x0704`; `gf100_pcie_{set_version,version,set_cap_speed,cap_speed,init,set_link}`; `gf100_pci_func`.
- Dependencies: G84 speed helpers and G92 version-supported probe.
- Integration role: common base for later Fermi/Kepler PCIe implementations.
- Risks: `gf100_pcie_cap_speed()` returns integer flags, not `enum nvkm_pcie_speed`; higher layers depend on that quirk.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/gf106.c`
- Purpose: GF106 family PCI backend using GF100 PCIe logic but NV40 MSI rearm.
- Important symbols: `gf106_pci_func`, `gf106_pci_new()`.
- Dependencies: GF100/G84/G92 shared helpers.
- Integration role: chipset binding.
- Risks: no custom logic beyond backend composition.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/gh100.c`
- Purpose: GH100 PCI backend with new config-space window location and no explicit MSI rearm work.
- Important symbols: `gh100_pci` sets `.cfg.addr/.size` from `NV_EP_PCFGM` range; `gh100_pci_msi_rearm()` is intentionally empty.
- Dependencies: Hopper XTL endpoint register header and `nvhw/drf.h`.
- Integration role: new-generation binding for PCI config register window.
- Risks: assumes top-level interrupt ACK is sufficient for MSI; no PCIe tuning hooks are provided.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/gk104.c`
- Purpose: Kepler PCIe backend adding Gen3 speed handling and cap/lnkctl synchronization.
- Important symbols: `gk104_pcie_{version_supported,set_cap_speed,cap_speed,set_lnkctl_speed,lnkctl_speed,max_speed,set_link_speed,init,set_link}`.
- Dependencies: GF100 version helpers, G84 current-speed helper, generic PCIe layer.
- Integration role: first backend that reasons about 8.0GT/s and separately tracks advertised cap, requested link-control, and actual max speed.
- Risks: many register fields use inverted encodings; `set_link()` can silently downshift requested speed twice; width remains ignored.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/gp100.c`
- Purpose: GP100 PCI backend with only a new MSI rearm write pattern.
- Important symbols: `gp100_pci_msi_rearm()` writes zero to `0x0704`; `gp100_pci_func` only defines config window and MSI rearm.
- Dependencies: common PCI core.
- Integration role: minimal Pascal binding; no per-backend PCIe tuning hooks here.
- Risks: PCIe management falls back to generic “no support” behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/nv04.c`
- Purpose: baseline legacy PCI backend selecting the earliest config-space aperture.
- Important symbols: `nv04_pci_func` sets `.cfg.addr = 0x001800`.
- Dependencies: common PCI core.
- Integration role: simplest backend for oldest chips.
- Risks: no MSI/PCIe hooks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/nv40.c`
- Purpose: NV40 backend with PRI-space MSI rearm.
- Important symbols: `nv40_pci_msi_rearm()` writes `0xff` to PCI offset `0x0068`; `nv40_pci_func`.
- Dependencies: common PCI core.
- Integration role: reused by some later backends for MSI rearm only.
- Risks: comment-free here; correctness depends on generation-specific MSI semantics.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/nv46.c`
- Purpose: alternate MSI rearm path for chips where PRI-based rearm is broken.
- Important symbols: `nv46_pci_msi_rearm()` uses `pci_write_config_byte()` directly on host PCI config space; `nv46_pci_func`.
- Dependencies: core PCI access, kernel `pci_dev`.
- Integration role: MSI workaround backend reused by G84/G92.
- Risks: bypasses normal MMIO config path intentionally; comment notes broken PRI behavior on multiple generations.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/nv4c.c`
- Purpose: NV4C legacy PCI backend.
- Important symbols: only `nv4c_pci_func` and constructor.
- Dependencies: common PCI core.
- Integration role: chipset binding.
- Risks: no extra policy.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/pcie.c`
- Purpose: generic PCIe management layer handling version upgrade, max/current speed reporting, and runtime link-speed requests.
- Important symbols: `nvkm_pcie_speed()` maps kernel bus enums to driver enums; `nvkm_pcie_oneinit()/init()/set_link()` coordinate backend hooks and cache requested `pci->pcie.speed/width`.
- Dependencies: per-backend `nvkm_pci_func.pcie` callbacks, kernel PCI bus speed values.
- Integration role: central orchestration layer used from PCI subdevice lifecycle in `base.c`.
- Risks: width is stored but backend APIs often ignore it; unknown bus speeds are clamped awkwardly (`0x17` treated as 8.0GT/s); version checks hard-fail link changes on pre-v2 PCIe.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pci/priv.h`
- Purpose: PCI private interface and backend vtable.
- Important symbols: `struct nvkm_pci_func` with config, init, MSI, and nested PCIe hooks; helper declarations for shared generation-specific routines.
- Dependencies: public `subdev/pci.h`.
- Integration role: contract between generic PCI core and per-generation backends.
- Risks: several helpers return non-enum ints for speed/version semantics, so callers need backend-specific interpretation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/Kbuild`
- Purpose: build manifest for PMU support and embedded firmware-backed backends.
- Important symbols: object list from `base.o` through `gp10b.o`.
- Dependencies: Kbuild only.
- Integration role: links generic PMU core, chip backends, and memx support.
- Risks: firmware header compilation is indirect via C sources, not listed here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/base.c`
- Purpose: common PMU subdevice framework: firmware selection, falcon queue manager setup, send/recv/intr dispatch, and lifecycle.
- Important symbols: `nvkm_pmu_fan_controlled()`, `nvkm_pmu_pgob()`, `nvkm_pmu_send()`, workqueue callback `nvkm_pmu_recv()`, `nvkm_pmu_ctor()/new_()`.
- Dependencies: firmware loader, falcon core/queue APIs, timer, Linux workqueues/completions/mutexes.
- Integration role: all PMU chip backends provide `struct nvkm_pmu_func`/fwif tables and instantiate through this file.
- Risks: PMU capability depends on firmware choice (`pmu->func->code.size`); constructor allocates multiple queues and bails on first failure without local cleanup details visible here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/fuc/gf100.fuc3.h`
- Purpose: embedded GF100 PMU falcon data/code image.
- Important symbols: `gf100_pmu_data[]` defines process tables, FIFO state, MEMX/I2C maps, and static data blobs; `gf100_pmu_code[]` is instruction memory with labeled offsets for PMU OS services (`rd32`, `timer`, `memx_exec`, `i2c_recv`, etc.).
- Dependencies: consumed by `pmu/gf100.c`; symbolic meaning aided by `fuc/os.h`.
- Integration role: built-in fallback firmware for no-external-firmware path.
- Risks: opaque binary-like arrays are difficult to audit; labels are comments only, so ABI changes require synchronized source generation elsewhere.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/fuc/gf119.fuc4.h`
- Purpose: embedded GF119 PMU firmware image for a later falcon ISA revision.
- Important symbols: `gf119_pmu_data[]` mirrors the same process/memx/i2c table structure with different constants; `gf119_pmu_code[]` implements the PMU OS routines for this generation.
- Dependencies: used by `pmu/gf119.c`; process IDs/messages align with `os.h`.
- Integration role: generation-specific built-in firmware.
- Risks: same opacity as other `.fuc*.h` assets; differences from `gf100` are mostly raw numbers, so behavioral diffs are not obvious from C alone.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/fuc/gk208.fuc5.h`
- Purpose: embedded GK208 PMU firmware image.
- Important symbols: `gk208_pmu_data[]` and `gk208_pmu_code[]` provide PMU OS state and program text; comments still identify major routines like `memx_exec`, `i2c_recv`, `idle`.
- Dependencies: visible consumer is not in this prompt, but structure matches other PMU firmware headers and `os.h`.
- Integration role: firmware payload for a newer ISA revision.
- Risks: partial-context file here has no direct C user shown, so only data shape is clear; maintaining these arrays manually would be error-prone.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/fuc/gt215.fuc3.h`
- Purpose: embedded GT215 PMU firmware image.
- Important symbols: `gt215_pmu_data[]` and `gt215_pmu_code[]` define the older PMU OS used by shared GT215/GF100-family support code.
- Dependencies: referenced indirectly via `gt215_pmu_*` symbols in later PMU backends; message/process layout matches `os.h`.
- Integration role: baseline firmware backing shared init/intr/send/recv helpers.
- Risks: enormous opaque instruction tables; comments give entry points but not semantics beyond routine names.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/fuc/os.h`
- Purpose: symbolic ABI header for PMU firmware “OS” messages, process names, MEMX opcodes, and I2C message bitfields.
- Important symbols: `PROC_*`, `KMSG_*`, `MEMX_*`, `I2C__MSG_*` field definitions.
- Dependencies: intended for both firmware-generation logic and host-side PMU protocol code.
- Integration role: documents the logical protocol embedded in the `.fuc*.h` firmware images.
- Risks: bitfield syntax like `24:31` is documentation-style, not C-evaluable macros; consumers must interpret these manually or via separate tooling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gf100.c`
- Purpose: GF100 PMU backend wiring built-in firmware and shared GT215 falcon ops.
- Important symbols: `gf100_pmu_reset()/enabled()` use MC gating; `gf100_pmu` vtable points at `gf100_pmu_code/data` and `gt215_pmu_*` runtime ops; `gf100_pmu_fwif[]` only offers the “nofw” path.
- Dependencies: MC subdev helpers, `gt215_pmu_flcn/init/fini/intr/send/recv`, embedded firmware header.
- Integration role: constructor for GF100-class PMU with statically linked firmware.
- Risks: `gf100_pmu_nofw()` always succeeds, so there is no alternate firmware-selection policy visible here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gf119.c`
- Purpose: GF119 PMU backend selecting the GF119 firmware image while reusing GF100 enable/reset and GT215 runtime ops.
- Important symbols: `gf119_pmu` vtable; `gf119_pmu_fwif[]`; `gf119_pmu_new()`.
- Dependencies: `gf119.fuc4.h`, `gf100_pmu_enabled/reset`, shared GT215 PMU helpers.
- Integration role: generation-specific firmware binding.
- Risks: same no-firmware-only selection model as GF100.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gk104.c`
- Purpose: GK104 PMU backend plus `pgob` power-gating control sequence and chipset-specific `0x00c800` workarounds.
- Important symbols: `magic_()/magic()` push magic command streams through `0x00c800/0x00c804`; `gk104_pmu_pgob()` toggles registers around fuse checks and optional `War00C800_0`; `gk104_pmu` vtable adds `.pgob`.
- Dependencies: fuse reads, config option parsing, sleep/timer helpers, shared GT215 PMU runtime, GF119-format firmware arrays renamed via macros.
- Integration role: Kepler PMU binding with extra board power-gating control beyond generic PMU messaging.
- Risks: heavily magic-number-based hardware sequence with chipset switch cases; optional workaround path is config-gated and undocumented beyond option name.
