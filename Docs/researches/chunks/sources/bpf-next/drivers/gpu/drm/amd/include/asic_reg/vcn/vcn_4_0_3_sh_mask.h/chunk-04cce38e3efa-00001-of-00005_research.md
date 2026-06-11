## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

**Purpose**  
Partial auto-generated-style register-definition header for AMD VCN 4.0.3/UVD hardware. It encodes MMIO register field layouts as `__SHIFT` and `__MASK` macros so driver code can pack/unpack bitfields without hardcoding literals.

**Important symbols / configuration**
- Include guard: `_vcn_4_0_3_SH_MASK_HEADER`.
- Address block annotation: `aid_uvd0_uvddec`, indicating this chunk is for a specific UVD/VCN decode register block.
- Core top-level register fields:
  - `UVD_TOP_CTRL__STANDARD__SHIFT/MASK`
  - `UVD_TOP_CTRL__STD_VERSION__SHIFT/MASK`
- Clock-gating control families:
  - `UVD_CGC_GATE` and `UVD_CGC_CTRL` define coarse clock-gate enables/modes for units like `SYS`, `UDEC`, `MPEG2`, `RBC`, `VCPU`, `MMSCH`, `PPU`.
  - Large repeated `*_SUVD_CGC_GATE`, `*_SUVD_CGC_GATE2`, and `*_SUVD_CGC_CTRL` families define finer-grained gating for subblocks such as `AVM`, `CDEFE`, `DBR`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT`, `SMP`, `SMPA`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, `UVD`.
- Codec/feature-specific bits visible in the masks:
  - `H264`, `HEVC`, `VP9`, `AV1`
  - `FBC_PCLK`, `FBC_CCLK`
  - `MPBE0`, `MPBE1`, `MPC1`
  - `SIT_NXT_CMN`, `SIT_NXT_DEC`, `SIT_NXT_ENC`
- Pattern is consistent: each field has a bit-position macro and a literal mask macro, with no helper functions.

**Dependencies**  
This header is self-contained in the visible chunk and includes no other headers. Its practical dependency is external driver code that knows register addresses and uses these bitfield constants when programming MMIO registers. The naming strongly implies pairing with companion register-offset headers, but those are not visible here.

**Integration role**  
This file sits at the hardware-definition layer of the AMD DRM driver stack. It is ABI/binary-tooling-relevant because these constants must exactly match the silicon register spec; higher-level power-management, decode/encode, and bring-up code will rely on these values to enable/disable clocks and configure block behavior safely.

**Risks**
- Extremely high duplication across `*_SUVD_CGC_GATE`, `*_GATE2`, and `*_CTRL` families makes silent copy/paste/spec-sync errors plausible.
- Bit definitions are hardware-contract data; any wrong mask/shift causes incorrect register writes with little type safety.
- The chunk is truncated mid-definition at `SCM_SUVD_CGC_CTRL__SRE_MODE__SHIFT`, so this is not a complete view of the header.
- Literal suffixes use `L`; consumers must still ensure register access code uses widths/types appropriate for the target platform.

**Study notes**
- Treat this as declarative spec data, not logic.
- Learn the hierarchy by grouping macros into:
  - coarse UVD top/CGC registers,
  - per-subblock `GATE`,
  - extended `GATE2`,
  - per-subblock `CTRL`.
- The repeated field names across subblocks suggest a templated hardware layout: once one block is understood, the rest mostly differ by register identity rather than field semantics.
- If tracing runtime behavior, look for code that combines companion register addresses with these `SHIFT/MASK` pairs using register-field helper macros.
