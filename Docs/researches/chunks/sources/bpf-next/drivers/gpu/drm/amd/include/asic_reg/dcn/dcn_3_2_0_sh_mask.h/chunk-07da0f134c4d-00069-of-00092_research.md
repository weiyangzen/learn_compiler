## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines C preprocessor constants for register field shifts and masks, almost entirely for `C20_PHY_CR3` lane 2 RX and lane 3 TX/RX PHY control/status blocks. The naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the packed bit mask, usually within 16-bit PHY-side registers.

Important symbol groups visible here include lane 2 RX equalization override and status fields, such as `RX_OVRD_EQ_IN_*`, `RX_EQ_ASIC_IN_*`, DFE tap fields, CTLE/VGA/AFE controls, CDR/VCO calibration controls, RX power-state controls, LBERT controls, adaptation controls, statistics counters, IQC controls, and analog transfer/interface fields under `ANA_XF_RX_*`. The later part begins lane 3 definitions: `LANE3_DIG_ASIC_*`, TX override inputs/outputs, TX power-control P-states, TX DCC/stat blocks, clock alignment, LBERT patterns, FIFO control, and analog TX override fields.

The file has no functions, types, includes, or executable logic in this visible chunk. Its dependency surface is macro consumers elsewhere in the AMDGPU DRM display driver, which use these constants to compose read/modify/write operations against ASIC registers. The header likely pairs with register-address definitions from nearby `*_offset.h` or similar generated ASIC headers, but that is not visible here.

Integration role: these masks are ABI-like hardware definitions. They form the contract between driver code and DCN 3.2 PHY hardware for programming lane power sequencing, equalization, calibration, loopback, signal detect, CDR/VCO behavior, and debug/stat counters. The repeated lane/register naming suggests mechanical generation from hardware register specs.

Risks and gotchas:
- A single wrong mask or shift would silently program the wrong hardware bits.
- Many fields are adjacent override-value/override-enable pairs; consumers must set both correctly.
- Reserved fields are explicitly named and masked; writes should preserve them unless hardware documentation says otherwise.
- The chunk starts mid-definition and ends mid-definition, so file-level guards, includes, address definitions, and the full final macro are not visible.
- There is at least one suspicious naming inconsistency in visible generated data: `C20_PHY_CR3_LANE2_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN_*` appears inside the P2 register group while most neighboring fields use `RX_P2_*`. Treat as generated hardware-spec text, not a typo to “fix” without source validation.

Study notes: read these macros as bitfield metadata, not driver behavior. To understand runtime behavior, search consumers of specific register groups such as `RX_PWRCTL_RX_PSTATE_P0`, `RX_ADPTCTL_ADPT_CFG`, `TX_PWRCTL_TX_CTL`, or `ANA_XF_RX_*` in the AMDGPU DCN code.
