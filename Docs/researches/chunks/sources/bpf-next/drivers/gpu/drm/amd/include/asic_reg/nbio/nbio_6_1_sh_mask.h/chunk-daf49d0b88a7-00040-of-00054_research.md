## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

Partial chunk of an AMDGPU NBIO 6.1 ASIC register shift/mask header. The visible code is entirely preprocessor definitions for Synopsys DWC E12MP PHY x4 register fields, mapping symbolic bitfield names to `__SHIFT` offsets and `MASK` constants for 16-bit register words.

Important symbol families:
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMN_DIG_MEM_CMN5_*` and `CMN6_*`: repeated memory/common register banks `B0`..`B7`, `R0`..`R31`, each exposing a full-width `DATA` field with shift `0x0` and mask `0xFFFFL`.
- `RAWCMN_DIG_CMN_CTL`: includes `PHY_FUNC_RST` and reserved high bits.
- `RAWCMN_DIG_MPLLA_*` / `MPLLB_*`: PLL bandwidth and spread-spectrum override controls, including override values, enable bits, SSC range, fractional control, clock select, and reserved fields.
- `RAWLANE0_DIG_*` and beginning of `RAWLANE1_DIG_*`: per-lane PCS/PMA/FSM/AON/IRQ bitfields for TX/RX control, reset/request overrides, link rate/width/power state, adaptation, calibration, tuning, lane numbering, interrupt masks, and status monitors.

Dependencies are implicit: this header supplies constants to C code that performs register read/modify/write operations elsewhere in the AMD DRM driver. It has no visible includes, functions, structs, or executable logic in this chunk. Its integration role is ABI/hardware-interface support: the exact macro names and bit layouts must match generated register-address headers and the GPU hardware specification.

Risks:
- Manual edits are high-risk because masks and shifts encode hardware contracts; a single wrong bit can corrupt PHY initialization, PLL setup, lane training, interrupt handling, or calibration.
- The chunk shows many repeated lane/common patterns, so copy/paste or generation drift could create lane-specific mismatches that compile cleanly but fail only on hardware.
- Reserved fields are explicitly named and masked; driver code should avoid writing nonzero reserved bits unless required by a documented sequence.
- `0xFFFFL` and other `L`-suffixed constants rely on C integer promotion behavior; consumers should use appropriate unsigned register-width types when composing values.

Study notes:
- Treat this as generated register metadata, not hand-written logic.
- Field names reveal the hardware domains: common PHY memory, MPLL A/B controls, PCS TX/RX handshake, PMA lane controls, FSM calibration shortcuts, always-on analog calibration/adaptation values, and RX IRQ status/clear/mask controls.
- For understanding call sites, search consumers for exact macro prefixes such as `RAWLANE0_DIG_PCS_XF_RX_PCS_IN`, `RAWCMN_DIG_MPLLA_BW_OVRD_IN`, or `RAWLANE0_DIG_IRQ_CTL_IRQ_MASK`.
- Lane 0 and lane 1 visible definitions are structurally parallel, suggesting per-lane replicated register blocks; verify with actual address macros before assuming identical offsets.
