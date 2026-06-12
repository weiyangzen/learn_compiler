# Chunk Research: chunk_9da2c9beb67a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 1-2379

## Scope and Role

This chunk is the opening segment of the generated AMD DPCS 4.2.2 register field header. It contains the MIT license header, the `_dpcs_4_2_2_SH_MASK_HEADER` include guard, and C preprocessor definitions for hardware register field shifts and masks. It is not executable code; its public surface is a large set of `#define` constants consumed by AMDGPU display code when composing or decoding memory-mapped register values.

The visible range contains 2,170 `#define` directives: one include-guard macro, 1,090 field `__SHIFT` definitions, and 1,079 field `MASK` definitions. The one-count mismatch is expected in this chunk because the range ends in the middle of `RDPCSTX3_RDPCSTX_CLOCK_CNTL`: its later shift definitions and masks are outside the requested range.

## Visible APIs

- Lines 8-9 define the include guard `_dpcs_4_2_2_SH_MASK_HEADER`.
- Lines 12-54 define CR address/data field masks for `DPCSSYS_CR0` through `DPCSSYS_CR4`. Each CR address and data register exposes a 16-bit field at shift `0x0`.
- Lines 57-228 define `PWRSEQ0` panel/backlight power-sequencer fields for GPIO enable/control/mask/readback, panel sequencing control/state, power-up and power-down delays, reference dividers, backlight PWM control, PWM period, PWM group locking, and a full-width spare register.
- Lines 229-400 repeat the same power-sequencer API shape for `PWRSEQ1`.
- Lines 401-1038 define a full `RDPCSTX0` transmitter/register block under `dpcssys_dpcs0_rdpcstx0_dispdec`.
- Lines 1040-1677 define the same full transmitter field set for `RDPCSTX1`.
- Lines 1679-2316 define the same full transmitter field set for `RDPCSTX2`.
- Lines 2318-2379 begin `RDPCSTX3`, completing `RDPCSTX3_RDPCSTX_CNTL` and starting `RDPCSTX3_RDPCSTX_CLOCK_CNTL`; this register continues beyond the chunk.

The macros follow the local AMD register-header naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset to shift an unmasked field value.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.
- Register names are instance-qualified (`PWRSEQ0`, `PWRSEQ1`, `RDPCSTX0`, `RDPCSTX1`, `RDPCSTX2`, `RDPCSTX3`) so callers can select the intended hardware block at compile time.

## Register Families

The `PWRSEQ0` and `PWRSEQ1` blocks expose panel power and backlight state. The GPIO registers define controls for `VARY_BL`, `DIGON`, and `BLON`, including enable bits, TX/RX/pull-up configuration, mask and receive fields, and A/Y output/readback bits. The panel sequencing registers define target state, sync enable, digital-on, backlight-on, override, polarity, current state, done status, delay timers, and reference dividers. The backlight PWM registers expose active count, fractional mode, enable, frame-start synchronization, post-frame-start update delay, period, period bit count, lock/update-pending state, update-at-frame-start, readback selection, and master-lock override.

The `RDPCSTX*` blocks define a replicated transmitter control surface. In the complete instances visible here (`RDPCSTX0`, `RDPCSTX1`, `RDPCSTX2`), the API covers:

- Core transmitter control: CBUS/SRAM/TX soft resets, lane bit-order and byte-order controls, per-lane FIFO enables, FIFO start/delay, interrupt masking, TX PLL update request/pending, CR/non-DPALT register block enables, and DPALT block status.
- Clocking: external reference clock enable, per-lane TX clock enables, TX/SRAM/OCLA clock gate controls, clock-on status bits, SRAM clock bypass, and alternate PHY reference clock enable.
- Interrupts: register FIFO overflow, DPALT disable/4-lane toggles, per-lane TX FIFO errors, clear bits, and mask bits.
- CR/PLL/SRAM access: PLL update data/address override, 16-bit CR address/data fields, SRAM memory power disable/force/state, and CR conversion FIFO status.
- Debug and access arbitration: scratch/spare registers, debug selector/count fields, DMCU DPALT disable/force-TX-clock-dis controls, driver access allow/blocked status, OCLA debug source selection, and PHY generic input/output buses.
- PHY controls: reset, TCA/APB reset, HDMI mode, reference range, RTUNE request/ack, reference-clock detection, SRAM init/load/bypass status, power-gating controls, loopback controls, per-lane reset/disable/clock-ready/data-enable/request/ack bits, termination/invert/equalization/high-protection controls, rate/width/detect-RX fields, lane p-state/MPLL/reference-clock controls, MPLLB fractional-N/SSC/multiplier/divider/calibration fields, fuse/equalization fields, RX load values, and VREG/pre-driver controls.

The repeated `RDPCSTX0`, `RDPCSTX1`, and `RDPCSTX2` definitions appear structurally identical in this chunk apart from the instance prefix. `RDPCSTX3` starts with the same pattern but is not complete in this range.

## Control Flow

There is no runtime control flow in this header. The effective control flow is at compile time:

1. A C source includes the ASIC-specific register offset header and this `*_sh_mask.h` header.
2. Register access helpers use offset macros from the companion offset header together with these shift/mask macros.
3. Writers position field values with the `__SHIFT` constants and constrain them with the matching mask.
4. Readers mask a register value and shift it back down to recover field values or status bits.

The hardware-facing sequencing implied by the field names is important even though it is not implemented here. For example, power sequencing code must coordinate panel target-state bits with done/state readbacks and delay/reference-divider registers; transmitter code must coordinate resets, clock enables, FIFO start, PLL update request/pending, PHY request/ack, and DPALT access/status bits in a safe order. This chunk only names those state bits.

## State Encoded by the Macros

All visible state is encoded as compile-time constants for 32-bit register fields, with most masks written using an `L` suffix. The macros describe writable controls, read-only or status-like fields, and bidirectional handshake fields:

- Reset and enable state: `*_SOFT_RESET`, `*_CLK_EN`, `*_FIFO_EN`, `*_PWR_EN`, `*_PANEL_PWRSEQ_EN`, `*_BL_PWM_EN`.
- Status and handshake state: `*_CLOCK_ON`, `*_PENDING`, `*_DONE`, `*_STATE`, `*_ACK`, `*_STABLE`, `*_CLK_RDY`, `*_RESULT`, `*_DRIVER_ACCESS_BLOCKED`.
- Timing and divider state: panel power-up/down delays, minimum power-down length, PWM period/count, reference dividers, SSC peak/step size, MPLL fractional fields, and byte-order fields.
- Per-lane state: lane 0-3 FIFO enable, bit/byte/pack order, PHY TX reset/disable/data-enable/request/ack, termination, invert, equalization, rate, width, p-state, and generic bus fields.
- Spare/debug state: scratch/spare full-width fields, debug selectors/counters, DMCU DPALT reserved mirrors, and OCLA source selectors.

Because this is generated register metadata, the literal field positions are the state contract. A one-bit shift or mask error would silently target the wrong hardware field.

## Dependencies

- This file depends on the AMDGPU display register-access convention that pairs `*_sh_mask.h` files with matching `*_offset.h` files. The matching offset file in this directory is `dpcs_4_2_2_offset.h`; this chunk does not define register addresses itself.
- It is part of the Linux AMD DRM include tree under `drivers/gpu/drm/amd/include/asic_reg/dpcs`, alongside other DPCS revisions such as `dpcs_4_2_0`, `dpcs_4_2_3`, and older `dpcs_2_*`/`dpcs_3_*` headers.
- Consumers are expected to use Linux/AMDGPU register helper macros or inline code that combines field masks, shifts, and MMIO offsets. Those helpers are outside this chunk.
- The repeated instance prefixes imply dependency on higher-level display topology code deciding which DPCS/RDPCSTX/PWRSEQ instance maps to a connector, PHY, link, or panel at runtime.
- The CR address/data definitions depend on a separate indirect control/register access protocol: this chunk exposes 16-bit fields but not the protocol timing, polling, or error handling.

## Risks and Invariants

- The file is generated hardware ABI data. Manual edits are high risk because mask/shift values must match the ASIC register specification exactly.
- `*_MASK_MASK` names are intentional where the field itself is named `..._MASK`; scripts or readers must not collapse duplicate-looking `MASK` tokens.
- Identically shaped instance blocks should not be deduplicated mechanically unless the entire driver include strategy changes. The instance prefix is part of the macro API and preserves compatibility with generated offset names and register-access call sites.
- Several fields are status or handshake bits (`*_ACK`, `*_PENDING`, `*_CLOCK_ON`, `*_DONE`, `*_STABLE`). Treating them as normal write-only controls in callers could cause broken polling, stalled hardware sequencing, or lost error information.
- Full-width masks such as `0xFFFFFFFFL` appear for scratch, spare, and PLL update override data. On platforms where `long` is wider than 32 bits this is still a 32-bit register mask by convention, so users should keep register values in fixed-width or driver-standard register types.
- This chunk starts the header but does not close the include guard. Any standalone extraction of only lines 1-2379 is not a compilable header fragment.
- The line range ends mid-register in `RDPCSTX3_RDPCSTX_CLOCK_CNTL`, after the `RDPCS_SRAMCLK_EN__SHIFT` macro and before the remaining shift definitions and all masks for that register.

## Unresolved Cross-Chunk References

- `RDPCSTX3_RDPCSTX_CLOCK_CNTL` continues after line 2379. The following chunk is needed for its remaining shifts and masks.
- The rest of the `RDPCSTX3` block, and likely later `RDPCSTX*`/DPCS blocks, are not visible here. Full instance coverage cannot be concluded from this chunk alone.
- The include guard terminator and any trailing generated definitions are outside this range.
- The companion register offsets in `dpcs_4_2_2_offset.h` are not part of this chunk, so this report cannot map any field macro to a concrete MMIO address.
- The actual call sites that read or write these fields are outside the header. Determining access ordering, lock context, polling timeouts, and valid field values requires cross-referencing AMDGPU display code and the hardware specification.
