## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated AMD GPU DPCS register bitfield header. It defines `#define` constants for register field shifts and masks, mostly 16-bit fields, for DPCSSYS CR2 lane/common blocks and the beginning of CR3 supervisor/common registers. There is no executable logic here; its purpose is to let driver code compose, extract, and update hardware register fields with symbolic names.

Important symbol pattern:

- `REGISTER__FIELD__SHIFT`: bit offset for a field.
- `REGISTER__FIELD_MASK`: bit mask for that field.
- Masks use `L` suffixed hex constants, typically constrained to `0x0000FFFFL`.
- Registers are grouped by comments such as `//DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` and `// addressBlock: dpcssys_cr3_rdpcstxcrind`.

Visible register families include:

- CR2 lane RX adaptation control: `DPCSSYS_CR2_LANEX_DIG_RX_ADPTCTL_*`
  - Config fields for CTLE, VGA, ATT, DFE, eye monitor, TGG, adaptation thresholds, step sizes, reset, status, slicer levels, DAC selection, and CR bank address/data.
- RX statistics and pattern matching: `DPCSSYS_CR2_LANEX_DIG_RX_STAT_*`
  - Sample counters, statistic counters, pattern/mask controls, correlation/stat source selection, valid-loss handling, and stop/start controls.
- Analog TX/RX override and status: `DPCSSYS_CR2_LANEX_DIG_ANA_*`, `DPCSSYS_CR2_LANEX_ANA_*`
  - TX power, clocks, termination, equalization, DCC, ATB measurement, RX CDR/VCO, calibration, slicer, AFE, signal detect, phase adjustment, and status fields.
- Raw lane PCS/PMA interface: `DPCSSYS_CR2_RAWLANEX_DIG_PCS_XF_*`, `DPCSSYS_CR2_RAWLANEX_DIG_PMA_XF_*`
  - TX/RX override input/output, PCS/PMA handshakes, reset/req/ack signals, data-rate/width/pstate controls, loopback, termination, ATE overrides, RX adaptation FOM/ack, and lane number.
- FSM and interrupt control: `DPCSSYS_CR2_RAWLANEX_DIG_FSM_*`, `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_*`
  - FSM override/status, fast calibration/adaptation flags, lock bits, DCC status, OCLA enables, IRQ status/clear/mask fields.
- CR3 supervisor block begins near the end:
  - `DPCSSYS_CR3_SUP_DIG_IDCODE_*`
  - `DPCSSYS_CR3_SUP_DIG_REFCLK_OVRD_IN`
  - MPLLA/MPLLB divider and HDMI clock override fields.

Dependencies are purely textual/preprocessor-level. Consumers must include this header alongside the matching address header that defines register offsets. This file supplies only masks and shifts, not register addresses or access functions. It likely integrates with AMDGPU register helpers that read/write indexed DPCS registers and use these symbols to pack field values.

Risks and maintenance notes:

- Because this is hardware ABI-facing data, any incorrect shift or mask can silently program the wrong hardware bits.
- Many fields are reserved or marked `NC`; writes should preserve reserved bits unless the hardware programming guide explicitly says otherwise.
- Field widths are implied by masks, not by typed enums, so callers must clamp values before shifting.
- Similar names appear across CR2 raw PCS/PMA and ATE variants; confusing `*_OVRD_IN`, `*_PCS_IN`, `*_PMA_IN`, and `*_OVRD_OUT` can invert control/status direction.
- The chunk starts mid-file and ends mid-symbol at `DPCSSYS_CR3_SUP_DIG_MPLLA_OVRD_IN_0__MPLLA_V2I__SHIFT`, so surrounding include guards, earlier CR2 definitions, and the rest of CR3 are not visible.

Study notes:

- Treat this as a register map, not hand-authored driver logic.
- To understand a driver write, pair the register offset macro from the companion header with these `__SHIFT`/`_MASK` macros.
- Common operation pattern is: clear `FIELD_MASK`, then OR `(value << FIELD__SHIFT) & FIELD_MASK`.
- The most behaviorally sensitive groups in this chunk are RX adaptation/calibration, analog override enables, IRQ mask/clear bits, and FSM fast-calibration flags.
