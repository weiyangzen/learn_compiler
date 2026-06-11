## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

Partial view of an AMD DRM ASIC register bitfield header. This chunk contains only preprocessor `#define`s for register field shifts and masks, mostly 16-bit DPCS/DPCSSYS PHY control/status registers. The naming convention is consistent: `<REGISTER>__<FIELD>__SHIFT` gives the bit offset and `<REGISTER>__<FIELD>_MASK` gives the field mask, with masks written as long integer hex constants such as `0x8000L`.

Important visible register groups:

- `DPCSSYS_CR0_LANE2_*`: tail of lane 2 RX statistic, MPHY, analog TX/RX override, calibration, status, signal-detect, DCC, and reserved analog register masks.
- `DPCSSYS_CR0_LANE3_*`: lane 3 ASIC override/ASIC in-out, TX power-state and power-up timing, RX statistics, analog TX override/status, and reserved analog fields.
- `DPCSSYS_CR0_RAWCMN_*`: common PHY/MPLL/AON fields for reset, MPLLA/MPLLB override, spread-spectrum control, common power-gating, SRAM boot/load, RTUNE values, VREF stats, resource handshake, and supervisor overrides.
- `DPCSSYS_CR0_RAWLANE0_*`: raw lane 0 PCS/PMA/FSM/IRQ interface fields, including TX/RX override inputs, PCS inputs/outputs, RX adaptation/equalization fields, FSM fast-calibration flags, IRQ status/clear/mask registers, and PMA lane override.

The file is configuration data for low-level register access rather than executable logic. It likely integrates with AMDGPU display/PHY code that composes register values using these masks and shifts, but this chunk does not show the consuming code or the corresponding register address definitions. There are no functions, structs, includes, or conditional compilation visible here.

Dependencies are implicit: consumers must know the matching register addresses and use compatible bitfield helper macros or manual mask/shift operations. The constants assume 16-bit fields/register windows in this visible region; many masks cover `0xFFFFL`, high-bit done/en flags, or reserved upper ranges.

Risks and cautions:

- Reserved fields are explicitly named and masked; write paths should preserve them unless hardware documentation says otherwise.
- Many control pairs use value plus override-enable bits, such as `*_OVRD_VAL` and `*_OVRD_EN`; setting the value without the enable bit may have no effect.
- Several self-clearing clock/update bits have `*_SELF_CLEAR_DISABLE` companions, so polling/update sequencing matters.
- Lane 2 and lane 3 definitions are largely parallel but not identical; copy/paste use across lanes can silently target the wrong symbol.
- The chunk starts and ends mid-file, so header guards, include context, earlier lane definitions, and trailing symbols are unavailable.

Study notes: read these symbols as a hardware register map. Useful clusters for orientation are TX power state (`TX_PSTATE_P0/P0S/P1/P2`), RX statistics counters (`RX_STAT_*`), MPLL common control (`RAWCMN_DIG_MPLL*`), FSM calibration shortcuts (`RAWLANE0_DIG_FSM_FAST_*`), and IRQ control (`RAWLANE0_DIG_IRQ_CTL_*`).
