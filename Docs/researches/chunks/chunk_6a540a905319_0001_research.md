# Chunk Research: chunk_6a540a905319_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`
Line range: 1-2277

## Scope

This chunk is the opening slice of the generated AMD VCN 4.0.5 shift/mask header. It starts with the AMD MIT-style license, opens the `_vcn_4_0_5_SH_MASK_HEADER` include guard, and begins the `uvd_uvddec` address block.

The range is data-only C preprocessor content. It contains no structs, functions, enums, inline helpers, executable statements, or local storage. Its purpose is to publish bit positions and bit masks for VCN/UVD clock-gating and submodule clock-control registers. The visible definitions cover `UVD_CGC_GATE`, `UVD_CGC_CTRL`, many `*_SUVD_CGC_GATE` registers, many `*_SUVD_CGC_GATE2` registers, and the first visible `*_SUVD_CGC_CTRL` registers through the start of `SAOE_SUVD_CGC_CTRL`. The chunk ends in the middle of the `SAOE_SUVD_CGC_CTRL` shift list at `SAOE_SUVD_CGC_CTRL__SIT_NXT_ENC_MODE__SHIFT`; its masks and later fields are outside this requested line range.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk has 2,202 visible `#define` lines, including the include guard macro. The rest are register-field constants consumed by C sources through normal preprocessor inclusion.
- `UVD_CGC_GATE` defines one-bit gate fields for legacy/core VCN blocks: `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, memory-interface paths, decode subblocks, `WCB`, `VCPU`, `MMSCH`, `LCM0`, `LCM1`, `MIF`, `VREG`, `PE`, and `PPU`.
- `UVD_CGC_CTRL` defines mode and timing fields for the top-level clock-gating controller: dynamic clock mode, delay timers, off delay, per-subblock mode bits, and top-level modes including `MMSCH_MODE`.
- The first `*_SUVD_CGC_GATE` family uses the same 32-bit layout across many register prefixes: `AVM`, `CDEFE`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`. Visible fields include generic submodules (`SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `SMPA`), codec-specific paths (`H264`, `HEVC`, `VP9`, `AV1`), and frame-buffer compression clocks (`FBC_PCLK`, `FBC_CCLK`).
- The `*_SUVD_CGC_GATE2` family adds second-word gate fields for newer or split blocks: `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, `SIT_NXT_CMN`, `SIT_NXT_DEC`, `SIT_NXT_ENC`, `SMPN_ENC`, and `SMPN_DEC`. Most prefixes share the same layout; `UVD_MPBE0_SUVD_CGC_GATE2` and `UVD_MPBE1_SUVD_CGC_GATE2` visibly expose only a reduced subset in this chunk.
- The visible `*_SUVD_CGC_CTRL` family starts at line 1830 and defines mode bits for `AVM`, `CDEFE`, `DBR`, `EFC`, `ENT`, `IME`, `MPC1`, `PPU`, and the start of `SAOE`. The common mode layout maps decode/encode submodule modes to bits 0-22, reserves a gap, then defines `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE` at high bits.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants used by VCN/JPEG driver code to construct bit masks, shift values into fields, clear fields, and poll hardware register state.

The typical consuming flow is:

1. A VCN 4.0.5 source file includes `vcn_4_0_5_offset.h` for register addresses and this `vcn_4_0_5_sh_mask.h` file for field masks and shifts.
2. Driver code reads an MMIO register with a `RREG32_SOC15`-style helper.
3. The code sets or clears fields using the `*_MASK` macros and shifts literal values with `*__SHIFT`.
4. The code writes the updated register with `WREG32_SOC15` or waits for a masked state with a SOC15 wait helper.

Observed direct consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.c`, which includes this header and uses `UVD_CGC_CTRL`, `UVD_CGC_GATE`, and `UVD_SUVD_CGC_GATE` definitions during clock-gating setup, and `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_5.c`, which also includes the same mask header.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register state: whether VCN/UVD clock domains are gated, which submodules participate in clock gating, and whether clock-gating behavior is dynamic or controlled by explicit mode bits.
- Consumer state affected by these definitions includes VCN top-level clock gating, decode core gating, codec-specific decode/encode paths, AV1/HEVC/VP9/H.264 paths, MPBE blocks, FBC clocks, and submodule mode programming.
- `*_MASK` constants are already shifted into their final bit position. `*__SHIFT` constants provide the bit index for code that needs to insert non-one-bit values or build fields from literals.
- Because these are generated hardware contracts, the macro names are part of the API. Token-pasting and direct references in VCN/JPEG driver code rely on exact register and field spelling.

## Dependencies

- The matching address/offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_offset.h`; this chunk supplies only field masks and shifts, not MMIO register offsets.
- Direct VCN 4.0.5 consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0_5.c`, which includes this file and uses visible macros in register read/modify/write sequences for CGC control and gates.
- Direct JPEG 4.0.5 consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_5.c`, which includes this header for shared VCN/JPEG register-field definitions.
- Register access depends on the AMDGPU SOC15 helpers and generated register-name aliases from the offset header, for example `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_WAIT_ON_RREG`, and `regUVD_CGC_*` names used by consumers.
- The underlying hardware dependency is the VCN 4.0.5/UVD register specification. This file is generated from that external ASIC register database; the generator and source database are not visible in this chunk.

## Risks And Invariants

- The main invariant is exact bitfield fidelity. A one-bit shift or mask error can gate the wrong hardware block, leave a required clock disabled, or keep power/clock domains active when the driver expects them to be gated.
- Top-level `UVD_CGC_GATE` and `UVD_CGC_CTRL` masks are consumed in multi-bit clear/set expressions. A wrong mask can silently affect unrelated register fields during read/modify/write.
- The repeated `*_SUVD_CGC_GATE` and `*_SUVD_CGC_GATE2` blocks look mechanically identical, but a consumer may use a specific prefix for a specific hardware block. Copying a field set between prefixes without preserving exact generated names can compile incorrectly or fail to compile.
- The high-bit masks use `L`-suffixed constants such as `0x80000000L`. Consumers should continue using unsigned-width register variables, as seen in VCN code, to avoid sign-extension surprises in intermediate expressions on unusual build configurations.
- Some visible layouts intentionally contain gaps, such as missing bits 0x17-0x1b in the `*_SUVD_CGC_CTRL` mode layout before `FBC_PCLK` and `FBC_CCLK`. Gap-filling by hand would not be safe.
- This requested range is not a complete standalone header: the include guard closes much later in the 8,614-line file, and the final visible register block is incomplete.
- Static analysis that expects each register section to contain both shifts and masks must account for chunk boundaries; `SAOE_SUVD_CGC_CTRL` is cut after shifts and before the corresponding masks in this chunk.

## Unresolved Cross-Chunk References

- Lines after 2277 contain the rest of `SAOE_SUVD_CGC_CTRL`, additional `*_SUVD_CGC_CTRL` sections, later VCN/JPEG field definitions, and the closing `#endif`.
- The chunk exposes field semantics but not register addresses. Full address resolution requires `vcn_4_0_5_offset.h` and the SOC15 base-index/address machinery.
- The exact generated-source rationale for repeated layouts, reduced `UVD_MPBE*` gate2 subsets, and reserved gaps is outside this chunk.
- The complete behavior of VCN/JPEG clock-gating flows depends on consuming source files beyond this header, especially the surrounding functions in `vcn_v4_0_5.c` after the visible include and clock-gating snippets.
- Whole-file validation must merge this chunk with later chunks before deciding whether all register sections have complete shift/mask pairs.
