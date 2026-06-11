## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 6.1 register bitfield mask header. The visible content defines `SHIFT` and `MASK` macros for many `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_*` registers, apparently Synopsys/DWC PCIe PHY raw common digital memory locations.

Important symbols are repetitive pairs like:

- `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B4_R0__DATA__SHIFT`
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B4_R0__DATA_MASK`

Every visible register field uses `DATA__SHIFT 0x0` and `DATA_MASK 0xFFFFL`, meaning the exposed field occupies bits `[15:0]` of the register value. The naming pattern encodes common block index (`CMN2` through visible `CMN6`), bank (`B0`-`B7`), and register index (`R0`-`R31`). The chunk starts mid-file and ends mid-token, so file guards, includes, address definitions, and any surrounding macro conventions are not visible here.

Dependencies are implicit C preprocessor use by AMDGPU driver code and likely companion register-offset headers. This file itself has no functions, types, includes, or executable logic in the chunk. Its integration role is ABI/hardware-description support: driver code can use these constants with MMIO/register helper macros to isolate or set 16-bit `DATA` fields without hard-coded shifts and masks.

Risks are mostly generated-header risks: macro names are extremely long and easy to mistype; all fields having identical masks can hide copy-generation errors; and `0xFFFFL` uses a `long` literal, which is normal in kernel headers but can matter in expressions if mixed with narrower or signed values. Since this is hardware-facing, incorrect names or masks would produce silent register programming bugs rather than compile-time failures.

Study notes: treat this as a register schema fragment, not hand-written logic. The useful structure is the addressable matrix: `CMN*` common memory blocks, `B*` banks, `R*` registers, each exposing a 16-bit `DATA` payload at bit 0. To understand actual hardware behavior, pair these mask macros with the corresponding register address header and the driver sites that read/write these specific `RAWCMNX_DIG_MEM` registers.
