## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It defines C preprocessor constants for register field shifts and masks, mostly 16-bit fields with `L`-suffixed hexadecimal masks. The visible slice is data-only: no functions, structs, includes, or executable logic appear.

Important symbol families visible:

- `C20_PHY_CR3_LANE1_DIG_RX_ADPTCTL_*`: lane 1 RX adaptation control fields for CTLE/VGA/ATT/DFE enablement, thresholds, adaptation reset, DFE tap status, slicer offsets, DCC offset overrides, SSM configuration/status, and fast-settle flags.
- `C20_PHY_CR3_LANE1_DIG_RX_STAT_*`: lane 1 RX statistic/sample counter, pattern match, counter enable, freeze, stop, and extended load-value bitfields.
- `C20_PHY_CR3_LANE1_DIG_ANA_XF_RX_*`: lane 1 RX analog interface override/status fields for power, CDR/VCO, signal detect, calibration, AFE override, slicer/IQ controls, loopback, termination, and analog control registers.
- `C20_PHY_CR3_LANE2_DIG_ASIC_*`: lane 2 ASIC-side lane/TX/RX override and status mappings, including reset/data enable/request/LPD/pstate/rate/width/loopback and calibration status.
- `C20_PHY_CR3_LANE2_DIG_TX_PWRCTL_*`: lane 2 TX power-state definitions for `P0`, `P0S`, `P1`, `P2`, power-up timing, TX control, and TX power state status.
- `C20_PHY_CR3_LANE2_DIG_TX_*`: lane 2 TX DCC, statistics, clock alignment, LBERT pattern/test, FIFO, and level calculation fields.
- `C20_PHY_CR3_LANE2_DIG_ANA_XF_TX_*`: lane 2 TX analog override/status/calibration/equalization/control register bitfields.

Dependencies are implicit: consumers need the C preprocessor and companion register-address definitions not shown in this chunk. These macros are typically paired with register read/modify/write helpers that combine `*_MASK` and `*_SHIFT` to encode or decode hardware fields.

Integration role: this header is ABI-adjacent hardware tooling for the AMD DRM display stack. It gives stable symbolic names for raw PHY/register bits so driver code can configure link training, analog RX/TX behavior, power sequencing, diagnostics, calibration, and loopback without hard-coding numeric bit positions.

Risks and caveats:

- The chunk begins and ends mid-file; the first visible line is missing `#`, and the final macro is truncated, so this partial view is not independently compilable.
- Incorrect use of reserved masks could write undocumented hardware bits.
- Lane-specific macro names are highly repetitive; copy/paste errors between lane 1 and lane 2 fields would be easy.
- Masks imply 16-bit register fields throughout this slice; callers must still use the correct register width/address from unavailable definitions.
- Generated register headers should generally be changed only from the upstream register source, not manually edited.

Study notes: read these macros by splitting names into register block, register name, field name, and suffix. `__SHIFT` gives the low bit position; `MASK` gives the occupied bits. For example, fields with matching names like `VAL` plus `OVRD_EN` represent a common override pattern: one field carries the override value and another enables the override path.
