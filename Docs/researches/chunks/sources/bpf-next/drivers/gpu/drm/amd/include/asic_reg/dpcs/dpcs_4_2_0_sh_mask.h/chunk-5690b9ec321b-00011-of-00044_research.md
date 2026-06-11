## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for DPCS 4.2.0. It defines C preprocessor constants for register field shifts and masks, mainly 16-bit register layouts under `DPCSSYS_CR0_RAWLANEX_*` and `DPCSSYS_CR1_*`. The file is data/configuration source rather than executable logic: consumers use these macros to compose, extract, and update hardware register fields safely.

Important symbol pattern:

- Each hardware register block is introduced by a comment such as `//DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_RX_OVRD_IN`.
- Each field has a `__FIELD__SHIFT` and matching `__FIELD_MASK`.
- Masks are hexadecimal constants with `L` suffix, usually within `0x0000FFFFL`, indicating visible registers are 16-bit-wide fields stored in C integer constants.
- Reserved fields are explicitly represented, for example `RESERVED_15_8_MASK`, which documents bit layout but should generally not be written except as part of preserving existing register values.

Major visible areas:

- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_*`: PCS transmit/receive interface override, input, output, ACK, adaptation, equalization, loopback, lane number, and ATE/test override fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_FSM_*`: lane FSM override/status/debug controls, fast calibration/adaptation flags, command/status monitors, lock bits, DCC flags, OCLA enable bits, and calibration status.
- `DPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_*`: interrupt status, clear, and mask bit definitions for RX/TX reset/request, rate, power state, adaptation, lane mode, phase calibration, loopback, and DCC on-demand events.
- `DPCSSYS_CR0_RAWLANEX_DIG_PMA_XF_*`: PMA interface override fields for lane PLL selection, supervisor state, TX/RX reset/request/data enable, PMA ACKs, RTUNE, MPHY PWM/async controls, and RX adaptation phase adjust.
- `DPCSSYS_CR1_SUP_DIG_*`: supervisor digital controls for IDCODE, reference clock override, MPLLA/MPLLB divider and HDMI clock overrides, PLL override/input/ASIC mirror fields, SSC peak/stepsize, fractional-N settings, charge pump settings, prescaler, RTUNE, bandgap, and level controls.
- `DPCSSYS_CR1_SUP_ANA_*`: analog control/status bitfields for prescaler, RTUNE, bandgap, MPLLA/MPLLB misc/control/override/ATB/CTR/reserved registers.
- `DPCSSYS_CR1_LANE0_DIG_ASIC_*`: beginning of CR1 lane 0 ASIC lane/TX override fields; the chunk ends mid-definition at `#def`, so this section is incomplete in the provided view.

Dependencies are implicit: this header depends on driver code including it alongside corresponding address/register-definition headers. No functions, types, includes, or build rules are visible in this chunk. Integration is through macro names that encode register block, register, and field; AMDGPU register access helpers can use these masks and shifts to form read-modify-write values.

Risks:

- Bitfield correctness is hardware-critical. A wrong mask or shift can alter unrelated PHY, PLL, interrupt, or calibration behavior.
- Many override-enable pairs exist, such as `*_OVRD_VAL` plus `*_OVRD_EN`; setting a value without the enable bit, or enabling stale values, can produce confusing hardware state.
- Reserved masks document occupied bits but do not imply safe writable fields.
- This chunk starts and ends inside the file, so include guards, surrounding generated metadata, address definitions, and later lane fields are not visible.
- The final visible line is truncated (`#def`), so no conclusions should be drawn about the following macro.

Study notes:

- Read these macros as a hardware register ABI: names are the contract between driver code and ASIC register layout.
- For any field update, use both the `SHIFT` and `MASK`; do not hard-code bit positions elsewhere.
- Compare `OVRD_IN`, `ASIC_IN`, and `OVRD_OUT` groups carefully: they often represent forced values, normal ASIC-driven values, and observed/forwarded outputs.
- PLL-related fields are duplicated for `MPLLA` and `MPLLB`; changes should preserve symmetry unless the hardware path intentionally selects one PLL.
- IRQ fields have separate status, clear, and mask registers; clearing an IRQ is distinct from masking future IRQs.
