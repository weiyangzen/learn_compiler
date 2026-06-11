## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD DPCS ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for 16-bit register layouts under `DPCSSYS_CR3_*` and `DPCSSYS_CR4_*` address blocks. There are no functions, types, includes, or executable logic visible here.

Important symbol families:

- `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_*`: RX/TX lane interrupt status, clear, and mask fields. These cover RX request/rate/pstate/adaptation/reset events, TX reset/request, lane transceiver mode, phase-2 calibration, loopback, and DCC-on-demand interrupts.
- `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_*`: PMA interface override/status fields for lane, supervisor, TX, RX, MPHY, RTUNE, and RX adaptation control.
- `DPCSSYS_CR3_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX FSM control, clock control, DCC/adaptation continuous status, LOS masking, data-enable override timing, and UPCS/OCLA enables.
- `DPCSSYS_CR3_RAWLANEX_DIG_PCS_XF_ATE_*`: ATE/test override fields for RX/TX rate, width, pstate, low-power detect, MPLL state, loopback, VBOOST, IBOOST, async data, LOS thresholds, VCO/ref load values, and RX valid override.
- `DPCSSYS_CR4_SUP_DIG_*`: CR4 supervisor digital fields for IDCODE, reference clock overrides, MPLLA/MPLLB divider and HDMI clock overrides, PLL configuration, SSC peak/stepsize, fractional-N fields, charge pump fields, prescaler, RTUNE, bandgap, analog status, and PLL power control.
- `DPCSSYS_CR4_SUP_ANA_*`: analog control masks for prescaler, RTUNE, bandgap, MPLLA/MPLLB misc/override/ATB/control/reserved registers.
- `DPCSSYS_CR4_LANE0_DIG_ASIC_*`: lane 0 ASIC input/output and override fields for TX/RX control, lane loopback, TX cursor settings, pstate/rate/width, async/MPHY modes, master-lane coordination, acknowledgements, RX validity/adaptation status.
- `DPCSSYS_CR4_LANE0_DIG_TX_PWRCTL_*`: lane 0 TX power-state and timing fields for `P0`, `P0S`, `P1`, `P2`, TX power-up timers, DCC DAC/bank access, clock alignment, LBERT, and RX statistic/match/stat control.

The naming convention is consistent: each field has a `__SHIFT` value and usually a matching `_MASK`. Masks are literal hex constants with `L` suffixes. Most registers are 16-bit-wide logical fields, with masks commonly ending at `0x0000FFFFL` and reserved fields named `RESERVED_*`.

Dependencies and integration role: this header is meant to be consumed by AMDGPU display/PHY register access code that composes or extracts bitfields using the generated shift/mask symbols. It does not depend on other visible code in this chunk, but its consumers likely pair these masks with address definitions from companion ASIC register headers.

Risks and caveats:

- The chunk begins mid-definition (`R3_RAWLANEX...`) and ends mid-register (`DPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1__STA`), so this is not a complete file view.
- Generated register headers are ABI/hardware-contract sensitive: changing a mask or shift silently changes MMIO programming behavior.
- Many override-enable fields sit next to override-value fields; callers must set both correctly or writes may have no hardware effect.
- Reserved masks are defined but should generally not be written as data fields unless a hardware sequence explicitly requires preserving or clearing them.
- Similar MPLLA/MPLLB and CR3/CR4 patterns invite copy/paste mistakes; field prefixes are the primary guardrail.

Study notes: treat this as hardware register metadata, not hand-authored logic. When reading users of this file, track the exact prefix, register block, lane number, and whether a symbol is an override input, ASIC input, status output, interrupt clear, or interrupt mask. For bitfield operations, verify that the value is shifted by the matching `__SHIFT` and constrained by the matching `_MASK`.
