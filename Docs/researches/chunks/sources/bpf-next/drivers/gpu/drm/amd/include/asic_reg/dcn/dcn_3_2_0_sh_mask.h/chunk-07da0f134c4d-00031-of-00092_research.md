## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2 register bitfield header. It defines C preprocessor `#define` constants for register field shifts and masks, mostly for `C20_PHY_CR0_RAWLANE1`, `RAWLANE2`, and the beginning of `RAWLANE3`. No functions, structs, includes, or executable logic are visible in this slice.

Important symbol pattern: each hardware register field has a `__SHIFT` constant giving the bit offset and a corresponding `_MASK` constant giving the bit mask, usually within 16-bit register layouts. Visible blocks cover RX/TX PCS, PMA, firmware crossbar, IRQ control, FSM control/status, calibration skips, margining, adaptation, CDR, DCC, PLL state, lane link numbers, loopback controls, and scratch/status registers.

Notable configuration areas include:

- RX IRQ masks/enables/status/clear fields for request, rate, pstate, adapt request/disable, reset, term control, margin start/error/init/finish/global events.
- TX IRQ masks/enables/status/clear fields for rate, request, reset, loopback enable/disable, RTUNE, term control, and lane transceiver mode events.
- TX/RX PCS and FW crossbar override/input/output fields such as `RESET`, `REQ`, `ACK`, `PSTATE`, `LPD`, `DATA_EN`, `INVERT`, `RATE`, `WIDTH`, `MPLL_EN`, and context selection.
- RX equalization and adaptation context fields such as `EQ_ATT_LVL`, `EQ_VGA_GAIN`, `EQ_CTLE_*`, `EQ_DFE_TAP1`, `ADAPT_MODE`, `ADAPT_SEL`, `DFE_BYPASS`, `DELTA_IQ`, `CDR_VCO_CONFIG`, and ppm drift fields.
- FSM/debug controls including jump address/bank, breakpoint registers, status monitor flags, firmware scratch registers, CR locks, fast/skip calibration toggles, and RX calibration completion status.

Dependencies are implicit: users of this header must pair these masks/shifts with register address definitions from other generated ASIC register headers and with AMDGPU/DCN register access helpers. This chunk itself has no visible dependency declarations.

Integration role: this header is ABI/binary-tooling-relevant because the numeric masks and shifts encode the hardware programming contract for DCN PHY registers. Driver code can use these constants to compose MMIO register values, extract hardware state, enable/clear interrupts, override PHY/PCS/FW handshakes, and control calibration or margining behavior per raw lane.

Risks: the file is highly repetitive and likely generated, so manual edits are dangerous. A single incorrect mask or shift can silently program the wrong hardware bit. Many fields are reserved and should generally be preserved or written only according to the hardware spec. The chunk begins and ends mid-file, including a truncated `RAWLANE3` definition at the end, so completeness and guard structure cannot be assessed here.

Study notes: read names by hierarchy: `C20_PHY_CR0_RAWLANE<N>_DIG_<block>_<register>__<field>_{SHIFT,MASK}`. Most visible fields are 1-bit flags, but some multi-bit fields include rates, widths, EQ settings, VCO/load values, margin values, IDs, scratch values, and FSM addresses. `RAWLANE2` repeats much of `RAWLANE1`; `RAWLANE3` appears to start the same pattern.
