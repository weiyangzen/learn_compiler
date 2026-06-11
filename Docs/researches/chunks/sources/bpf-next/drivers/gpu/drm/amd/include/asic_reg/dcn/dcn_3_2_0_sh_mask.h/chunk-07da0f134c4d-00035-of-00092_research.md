## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines `#define` constants for 16-bit register fields: each hardware register field gets a `__SHIFT` value and a matching `__MASK` value, using names under the `C20_PHY_CR0_LANEX_DIG_*` prefix. The visible slice covers Display PHY lane digital TX/RX control, override, status, calibration, adaptation, CDR/VCO, LBERT, statistic counter, and analog interface registers.

Important symbol groups include:

- TX ASIC interface and overrides: `C20_PHY_CR0_LANEX_DIG_ASIC_TX_ASIC_IN_*`, `*_OUT`, `*_OVRD_MISC`.
- TX power sequencing: `TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2`, `TX_PWRUP_TIME_*`, `TX_CTL`, `TX_STATUS`.
- TX DCC, calibration, FIFO, LBERT, clock alignment, and analog override/status fields.
- RX ASIC override/input/output groups: `ASIC_RX_OVRD_IN_*`, `ASIC_RX_ASIC_IN_*`, `ASIC_RX_EQ_ASIC_IN_*`, `ASIC_RX_ASIC_OUT_0`.
- RX power, VCO/CDR, LBERT, DPLL, adaptation, SSM, statistic, IQC, and analog RX controls.
- Many fields follow an override pattern: data/value bitfield plus `*_OVRD_EN` bit, for forcing analog or ASIC-visible values.

Dependencies are purely preprocessor-level. This header does not include code, types, or functions in the visible chunk; it is consumed by DRM AMD display driver register access code that needs stable masks/shifts for register read-modify-write operations. Integration likely happens through generated register tables/macros elsewhere, but this chunk itself only exposes constants.

Risks and gotchas:

- The chunk begins mid-definition (`IN_1__DETECT_RX_REQ__SHIFT` appears truncated), so the first visible symbol is incomplete in this view.
- These constants encode hardware ABI/register layout; incorrect masks or shifts can silently corrupt adjacent hardware fields.
- Reserved fields are explicitly named and masked. Driver code should generally avoid writing non-reset values to reserved bits unless hardware documentation requires it.
- Repeated P-state layouts are mostly parallel, but there are visible naming irregularities such as `RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN`, which may be generated from upstream metadata and should not be “fixed” without checking the source register spec.
- All masks are 16-bit-style literals with `L` suffix, so callers should preserve integer width expectations when combining with larger register access helpers.

Study notes: read these macros as a hardware map, not business logic. The register name before `__` identifies the register; the field name after `__` identifies the bitfield. Use `MASK` to isolate or clear a field and `SHIFT` to position values. The visible chunk is especially useful for understanding PHY lane TX/RX bring-up sequencing, equalization/adaptation controls, analog override paths, and diagnostic counters in DCN 3.2.
