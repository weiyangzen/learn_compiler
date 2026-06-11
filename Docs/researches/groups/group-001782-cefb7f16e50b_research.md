## `sources/bpf-next/drivers/gpu/drm/radeon/r100d.h`
- Purpose: low-level command processor and register definition header for early Radeon parts. It defines CP packet encodings (`CP_PACKET0/2/3`, `PACKET0/2/3`) plus a large MMIO/PLL register map with bitfield pack/unpack helpers.
- Important symbols/config: packet3 opcodes for draw, index buffer, clear, and bitblt; reset/control/status registers such as `R_0000F0_RBBM_SOFT_RESET`, `R_0007C0_CP_STAT`, `R_000E40_RBBM_STATUS`; display/interrupt registers; MC/AGP/FB location registers; PLL and display power-management bits near the end.
- Dependencies: relies on generic bitfield helper macros like `REG_SET`; consumed by C sources that build ring commands or inspect hardware status. The `S_/G_/C_` macro pattern is the ABI for packing, extracting, and clearing fields.
- Integration role: shared hardware contract layer for command submission, reset, fence/idle polling, memory-controller programming, and clock/display control. In this subset it is directly used by `r200.c` and `r420.c`.
- Risks: hand-maintained register tables are brittle; a wrong shift/mask silently corrupts hardware programming. There are many alias-style definitions for the same bit positions (`*_STAT`, `*_AK`), so using the wrong semantic name is easy.
- Study notes: this header is mostly machine-oriented, not policy-oriented. Read it as the chip ABI: packet formats first, then status/reset/control blocks, then PLL/mmreg convenience constants.

## `sources/bpf-next/drivers/gpu/drm/radeon/r200.c`
- Purpose: R200-family command submission validation plus a DMA copy helper. The file computes vertex sizes from hardware vertex-format words, patches relocations into IBs, tracks render/texture state, and exposes the register-safe bitmap setup.
- Important symbols/config:
  - `r200_get_vtx_size_0()` / `r200_get_vtx_size_1()` decode vertex attribute layout from `R200_SE_VTX_FMT_*`.
  - `r200_copy_dma()` emits ring commands for VRAM/TTM page copies, chunking into `0x1FFFFF` byte loops and fencing the work.
  - `r200_packet0_check()` is the core CS validator/rewriter for packet0 writes. It updates `struct r100_cs_track`, enforces relocations, injects tiling flags, and rejects forbidden registers.
  - `r200_set_safe_registers()` installs `r200_reg_safe_bm` into `rdev->config.r100`.
- Dependencies: uses `radeon_cs_parser`, `radeon_ring`, `radeon_fence`, BO relocation helpers, `r100_track.h`, `r100d.h`, and R200 register constants from other headers. It depends heavily on common Radeon CS helpers like `radeon_cs_packet_next_reloc()` and `r100_reloc_pitch_offset()`.
- Integration role: this is the R200 KMS command-stream safety layer between userspace IBs and hardware. It also provides a GPU-side copy path used for BO movement through the graphics ring.
- Risks:
  - Validation logic is register-by-register and stateful; missing a tracked field can permit bad draws or reject valid ones.
  - Tiling flags are rewritten unless `RADEON_CS_KEEP_TILING_FLAGS` is set, so relocation metadata must stay consistent with userspace expectations.
  - The texture-format handling for `R200_TXFORMAT_DXT23`/`DXT45` maps to `R100_TRACK_COMP_DXT1` in this file; that is worth verifying during deeper study.
  - `r200_copy_dma()` uses a hardcoded MMIO register address `0x720`, so meaning must be confirmed from chip docs when auditing DMA behavior.
- Study notes: follow `r200_packet0_check()` by state domain: color/depth buffers, textures, draw control, then vertex-format registers. The file’s real value is the IB patching and `track` bookkeeping, not the small helpers.

## `sources/bpf-next/drivers/gpu/drm/radeon/r300.c`
- Purpose: main R300/R350/RV350/RV370/RV380 family implementation. It covers PCIe GART setup, fence/ring bring-up, GPU init/reset, MC programming, suspend/resume lifecycle, debugfs hooks, and R300/R500-era CS parsing.
- Important symbols/config:
  - PCIe indirect access and GART: `rv370_pcie_rreg()`, `rv370_pcie_wreg()`, `rv370_pcie_gart_*()`.
  - Ring/fence setup: `r300_fence_ring_emit()`, `r300_ring_start()`.
  - Init/reset paths: `r300_gpu_init()`, `r300_mc_init()`, `r300_mc_program()`, `r300_asic_reset()`, `r300_startup()`, `r300_init()/resume()/suspend()/fini()`.
  - CS validation: `r300_packet0_check()`, `r300_packet3_check()`, `r300_cs_parse()`, `r300_set_reg_safe()`.
- Dependencies: pulls in Linux PCI/debugfs/seq APIs, DRM/Radeon core types, `r100_track.h`, register-safe bitmaps, `r300d.h`, `rv350d.h`, and many shared helpers from older Radeon generations (`r100_*`, `radeon_*`).
- Integration role:
  - Hardware init layer: posts the GPU, configures MC/GART, enables IRQ/fence/IB infrastructure, and starts the CP.
  - Runtime validation layer: parses userspace command streams, rewrites buffer addresses through relocations, and enforces ownership for HyperZ/CMASK features.
  - Diagnostics layer: exposes PCIe GART state in debugfs.
- Risks:
  - Reset path is fragile by the file’s own comments; CP reset can hard-lock hardware on some parts.
  - Multiple idle waits, `udelay`, and `mdelay` sequences are hardware-timing-sensitive.
  - CS validation is full of family-specific exceptions (`RV515`, `RV530`, HyperZ/CMASK ownership); regressions are easy when extending register allowlists.
  - Pipe-count logic depends on exact PCI device IDs and family checks.
- Study notes:
  - `r300_packet0_check()` and `r300_packet3_check()` are the best entry points for understanding the security/validation model.
  - `r300_reg_safe_bm` and `r100_cs_track` are central even though not shown here.
  - The file mixes true R300 logic with reused RV370 PCIe/GART code and some R500-era validation branches.

## `sources/bpf-next/drivers/gpu/drm/radeon/r300_reg.h`
- Purpose: semantic register and packet description header for R300/R500-class 3D engines. Unlike the `*d.h` headers, this one explains pipeline behavior and groups registers by function.
- Important symbols/config:
  - VAP/vertex pipeline: `R300_VAP_*`, `R300_SE_VTE_CNTL`, input routing, program upload, vertex-program instruction encoding.
  - Raster/GB state: `R300_GB_*`, `R300_RS_*`, scissors/cliprects, culling, AA positions.
  - Texture state: `R300_TX_*` registers, formats, wrap/filter modes, offsets, pitch, tiling bits.
  - Fragment program ISA: `R300_PFS_*`, `R300_FPI*` encodings.
  - Render/depth state: `R300_RB3D_*`, `R300_ZB_*`, blending, HyperZ, zmask/hiz.
  - Packet3 constants and primitive encodings near the end.
- Dependencies: consumed by family code such as `r300.c` and `r420.c` when programming the ring or decoding command streams. Many values are intended for direct ring/MMIO writes.
- Integration role: authoritative semantic map for the fixed-function and programmable graphics pipeline. It is the bridge between raw register numbers and higher-level concepts like interpolators, texture formats, shader uploads, and depth compression.
- Risks:
  - The file explicitly marks many fields as “GUESS”, “wild guesses”, or reverse-engineered observations.
  - Some semantics are documented experimentally rather than from vendor specs, so portability across close ASIC variants is uncertain.
  - Duplicate/overlapping definitions with other Radeon headers can cause confusion if mixed casually.
- Study notes:
  - The comments are unusually valuable; they describe packet layout, shader instruction models, clip-space quirks, and texture-state grouping.
  - The repeated `1440` clip/scissor offset and the split TEX/ALU fragment-program model are notable architecture-specific details.

## `sources/bpf-next/drivers/gpu/drm/radeon/r300d.h`
- Purpose: compact low-level R300-family register/bitfield header in the autogenerated-looking `R_/S_/G_/C_` style, plus CP packet macros.
- Important symbols/config:
  - Packet encoders and opcodes, including `PACKET3_3D_CLEAR_CMASK` absent from earlier families.
  - MC/AGP location registers (`R_000148_MC_FB_LOCATION`, `R_00014C_MC_AGP_LOCATION`, `R_00015C_AGP_BASE_2`, `R_000170_AGP_BASE`).
  - CP/RBBM status bits for reset/idle diagnosis.
  - `R_0000F0_RBBM_SOFT_RESET` fields include R300-specific engines such as `VAP`, `GA`, `IDCT`.
  - `R_00000D_SCLK_CNTL` exposes force-on bits for clock domains used during resume/startup.
- Dependencies: used directly by `r300.c` for reset, clock resume, MC programming, and status dumps. It complements `r300_reg.h`: this file is for bitfield packing, the other for semantic pipeline programming.
- Integration role: hardware ABI surface for lifecycle code, especially reset/clock/MC paths and packet emission.
- Risks:
  - Overlaps with `r100d.h` and `r420d.h` in naming and packet macros; include discipline matters.
  - Because it is more raw than `r300_reg.h`, misuse of `S_` setters can easily write wrong fields without semantic guardrails.
- Study notes: treat this as the “register packing” companion to `r300_reg.h`. In this subset, the most relevant parts are `SOFT_RESET`, `RBBM_STATUS`, `CP_STAT`, and `SCLK_CNTL`.

## `sources/bpf-next/drivers/gpu/drm/radeon/r420.c`
- Purpose: R420/RV410/RV530-era family glue on top of the R300 infrastructure. It adds power-profile defaults, pipe discovery/programming, MC indirect access, CP errata handling, and family-specific startup/resume/init flows.
- Important symbols/config:
  - Power management defaults: `r420_pm_init_profile()`.
  - Pipe setup: `r420_pipes_init()` reads `R400_GB_PIPE_SELECT`, applies device-specific overrides, programs tiling/pipes, and derives `num_gb_pipes`/`num_z_pipes`.
  - MC indirect accessors: `r420_mc_rreg()` / `r420_mc_wreg()`.
  - Clock/CP errata handling: `r420_clock_resume()`, `r420_cp_errata_init()`, `r420_cp_errata_fini()`.
  - Lifecycle: `r420_startup()`, `r420_init()/resume()/suspend()/fini()`.
  - Debugfs: `r420_debugfs_pipes_info_*()`.
- Dependencies: builds on `r300.c` services (`r300_mc_program()`, `r300_mc_init()`, RV370 PCIe GART helpers), uses AtomBIOS or combios depending on `rdev->is_atom_bios`, and relies on R100/Radeon common code for CP, IRQ, BO, AGP, and PM.
- Integration role: specialization layer for later R3xx/R4xx ASICs. It reuses the R300 configuration namespace (`rdev->config.r300`) but swaps in `r420_reg_safe_bm` and R420-specific clock/pipe/errata behavior.
- Risks:
  - CP errata workaround is mandatory for some chips and tightly coupled to ring lifecycle; missing init/fini pairing can leave scratch resources or CP state inconsistent.
  - Pipe-count detection mixes register probing with PCI ID exceptions.
  - BIOS handling is bifurcated between AtomBIOS and combios, so init/resume paths must stay aligned.
- Study notes:
  - `r420_startup()` is best read as a delta against `r300_startup()`.
  - The file demonstrates how family variants are layered in this driver: reuse common infra, override only the pieces with proven hardware differences.

## `sources/bpf-next/drivers/gpu/drm/radeon/r420d.h`
- Purpose: low-level R420-family register/bitfield header for MC indirect access, CP/RBBM status, and expanded clock-domain force bits.
- Important symbols/config:
  - MC indirect registers: `R_0001F8_MC_IND_INDEX`, `R_0001FC_MC_IND_DATA`.
  - CP and GUI status blocks: `R_0007C0_CP_STAT`, `R_000E40_RBBM_STATUS`.
  - Clock control: `R_00000D_SCLK_CNTL` includes R420-specific force bits such as `FORCE_VAP`, `FORCE_SR`, `FORCE_PX`, `FORCE_TX`, `FORCE_US`, `FORCE_SU`.
- Dependencies: used by `r420.c` for MC indirect read/write, reset diagnostics, and `r420_clock_resume()`. Similar conventions to `r300d.h` and `r100d.h`.
- Integration role: chip-ABI companion for R420 lifecycle code, especially when direct indexed MC access or domain forcing is needed.
- Risks:
  - Very similar naming across generations can hide semantic differences in individual bits.
  - These macros are used in sensitive paths like clock bring-up and reset recovery, where a single wrong field can destabilize the device.
- Study notes: compare this header with `r300d.h` to see what changed for R420-class parts: mostly extra functional blocks and the indexed MC interface rather than a wholesale new command model.
