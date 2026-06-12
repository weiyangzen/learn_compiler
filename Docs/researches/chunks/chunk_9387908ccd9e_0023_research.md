# Chunk Research: chunk_9387908ccd9e_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 53621-55194

## Scope

This chunk is the final chunk of a generated AMD DPCS 3.1.4 register shift/mask header. It contains preprocessor constants only: every usable API surface is a `#define` naming a hardware register field shift or mask. There are no functions, structs, enums, inline helpers, or executable C control flow in this range.

The range starts in the middle of the `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD` definitions, then covers complete address blocks for CR1, RDPCSPIPE0/1 DPALT PHY control, DCIO UNIPHY2/3/4 reserved macro control arrays, RDPCSTX2 transmitter and PHY controls, CR2, PWRSEQ0, and PWRSEQ1. The file ends in this chunk with the closing `#endif`.

## APIs And Exported Macros

The exported interface is a set of globally visible preprocessor symbols consumed by AMDGPU display code and register helper macros. The naming convention is:

- `<register>__<field>__SHIFT` for the bit position.
- `<register>__<field>_MASK` for the bit mask.

Major exported groups visible in this chunk:

- `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD` and `RDPCSTX1_RDPCS_TX_PLL_UPDATE_DATA_OVRRD`: PLL update override address/data field constants. The chunk contains the trailing address mask and the full data override pair.
- `DPCSSYS_CR1_DPCSSYS_CR_ADDR` and `DPCSSYS_CR1_DPCSSYS_CR_DATA`: 16-bit CR bus address/data fields for CR1.
- `RDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `RDPCSPIPE1_RDPCSPIPE_PHY_CNTL6`: pipe-level DPALT control/status bits for DP4 mode, DPALT disable, and DPALT disable acknowledge.
- `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED57`, with equivalent `DCIO_UNIPHY3...` and `DCIO_UNIPHY4...` series: full 32-bit reserved macro-control fields.
- `RDPCSTX2_*`: a large transmitter block covering top-level TX control, clocks, interrupts, PLL/CR access, SRAM power, scratch/spare registers, PHY control registers 0-17, PHY fuse registers 0-3, RX load values, DMCU DPALT controls, driver-access gating, byte-order changes, and PLL update overrides.
- `DPCSSYS_CR2_DPCSSYS_CR_ADDR` and `DPCSSYS_CR2_DPCSSYS_CR_DATA`: 16-bit CR bus address/data fields for CR2.
- `PWRSEQ0_*` and `PWRSEQ1_*`: duplicated panel power-sequencer and backlight PWM register field constants.

The chunk contributes 1,291 `#define` lines. Most registers define exact shift/mask pairs; a few single full-register fields, such as scratch, spare, reserved macro-control, and PLL update data override, expose a `0xFFFFFFFFL` mask.

## Register Block Structure

`dpcssys_dpcssys_cr1_dispdec` maps CR1 register access. `DPCSSYS_CR1_DPCSSYS_CR_ADDR` and `DPCSSYS_CR1_DPCSSYS_CR_DATA` both expose 16-bit fields at shift 0, suggesting indirect CR register addressing/data write or read paths.

`dpcssys_dpcs0_rdpcspipe0_dispdec` and `dpcssys_dpcs0_rdpcspipe1_dispdec` expose only `RDPCSPIPE*_RDPCSPIPE_PHY_CNTL6`. The visible fields are all DP alternate-mode related: 4-lane mode selection, disable request, and disable acknowledge.

`dpcssys_dcio_dcio_uniphy2_dispdec`, `...uniphy3...`, and `...uniphy4...` are arrays of reserved UNIPHY macro-control registers. Every reserved register in this chunk has `UNIPHY_MACRO_CNTL_RESERVED` at shift 0 with mask `0xFFFFFFFFL`.

`dpcssys_dpcs0_rdpcstx2_dispdec` is the largest block in the chunk. It defines:

- TX resets, FIFO/lane enablement, lane bit order, packing mode, register-block enablement, DPALT status, PLL update request/pending, and TX soft reset in `RDPCSTX2_RDPCSTX_CNTL`.
- Reference, TX lane, SRAM, and OCLA clock controls and clock-on status bits in `RDPCSTX2_RDPCSTX_CLOCK_CNTL`.
- FIFO overflow, DPALT toggles, lane FIFO errors, clear bits, interrupt mask bits, and FIFO-disabled status/mask bits in `RDPCSTX2_RDPCSTX_INTERRUPT_CONTROL`.
- CR address/data and PLL update data registers used for indirect access or PHY/PLL programming.
- SRAM power gating state and force controls in `RDPCSTX2_RDPCS_TX_SRAM_CNTL`.
- A broad PHY register set covering reset/test powerdown, HDMI mode, reference ranges, tuning request/ack, coefficient selection, PHY lanes, MPLL/refclock controls, data enables, disable/request/ack handshakes, power states, current/voltage/equalization trims, fuse-derived EQ and PLL tuning fields, and generic in/out buses.
- DMCU DPALT shadow or reserved controls for per-lane reset/disable/clock-ready/data-enable/request/ack and P-state/MPLL/ref-clock fields.
- Driver access arbitration via `RDPCSTX2_RDPCSTX_DPALT_CONTROL_REG`.
- Per-lane byte-order transform fields in `RDPCSTX2_RDPCS_CNTL3`.

`dpcssys_pwrseq0_dispdec_pwrseq_dispdec` and `dpcssys_pwrseq1_dispdec_pwrseq_dispdec` are nearly identical. Each defines GPIO enable/control/mask/A-Y fields for `VARY_BL`, `DIGON`, and `BLON`; panel power sequence enable/target/override/polarity/state/delay fields; reference dividers; PWM active count, period, fractional enable, enable status, update delay, override bits; group lock and update-at-frame-start bits; and a 32-bit spare register.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is data-driven through ordering:

1. Address-block comments group related hardware registers.
2. Each register comment is followed by its field shifts.
3. Corresponding masks for the same fields follow the shifts.
4. Later driver code can combine a field value with the shift and mask constants to construct read-modify-write operations.

The chunk ends the whole header with `#endif`, so preprocessing of the include guard or conditional wrapper opened in an earlier chunk terminates here.

## State Model

The state represented here is external hardware state, not C memory state. Important state categories visible in field names include:

- Reset and power state: `RDPCS_CBUS_SOFT_RESET`, `RDPCS_SRAM_SOFT_RESET`, `RDPCS_TX_SOFT_RESET`, PHY resets, SRAM memory power disable/force/state, PHY power states, MPLL enable, and panel power-sequence target/state/done fields.
- Clock state: external refclk, TX lane clocks, aggregate TX clock, SRAM clock, OCLA clock, PHY ref alternate clock, clock gate disables, and clock-on indicators.
- Lane state: per-lane TX FIFO enablement, packing order, bit/byte order changes, DP lane resets/disables/data enables, request/ack handshakes, EQ/fuse trim fields, and generic PHY buses.
- Interrupt state: FIFO overflow/error status, DPALT toggle status, clear bits, mask bits, and FIFO disabled status.
- Panel/backlight state: panel sync/DIGON/BLON states and overrides, delay counters, PWM active/period counts, fractional enable, frame-start update synchronization, and group-lock pending/readback controls.
- Access arbitration state: DPALT driver access allow/block fields and DMCU DPALT block/force clock-disable fields.

Because these are macros, the header itself does not enforce legal state transitions. Sequencing constraints are implied by hardware field names and must be enforced by consumers.

## Dependencies

Visible dependencies are preprocessor-level only:

- Consumers must include this header to obtain field masks and shifts for DPCS 3.1.4 registers.
- Consumers also need register address definitions from companion ASIC register offset headers; this chunk provides field layout, not register addresses.
- Field names are tied to AMD display hardware naming and are likely consumed by AMDGPU/DC register access helper macros such as field setters/getters in other files.
- The closing `#endif` depends on an include guard or conditional opened before this chunk.

No local C declarations in this range depend on other declarations from the same chunk. The only relationships are naming consistency between shifts and masks for the same register field.

## Risks And Sharp Edges

- Generated-header drift is the main risk. Any typo in a mask, shift, register prefix, or field suffix becomes a silent hardware programming bug because the C compiler cannot validate register semantics.
- The first line of the chunk is only the mask for `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD`; its matching shift is outside this chunk. Merged research must avoid treating that register as fully introduced here.
- Several fields intentionally contain duplicated words such as `_MASK_MASK` for fields whose hardware name ends in `MASK`. This is syntactically expected in generated AMD headers but can confuse ad hoc parsers.
- Reserved UNIPHY registers expose full 32-bit masks. Downstream writes to reserved fields are risky unless hardware programming guides explicitly require them.
- `RDPCSTX2` and `PWRSEQ0/1` fields control resets, clocks, lane enablement, PLL updates, panel power, and backlight PWM. Incorrect use can cause link training failures, display blanking, panel timing violations, or power-management bugs.
- `PWRSEQ0` and `PWRSEQ1` are structurally duplicated. Copy/paste or generated-name errors can accidentally target the wrong sequencer instance while still compiling.
- The final `#endif` means any chunk merge or extraction that drops this tail can leave the header unterminated.

## Unresolved Cross-Chunk References

- The opening include guard and any file-level comments, license, generation metadata, and companion include context are before this chunk.
- `RDPCSTX1_RDPCS_TX_PLL_UPDATE_ADDR_OVRRD__RDPCS_PLL_UPDATE_ADDR_OVRRD__SHIFT` is expected immediately before line 53621 but is outside this range.
- Earlier chunks likely define `RDPCSTX0`, `RDPCSTX1`, other pipe/UNIPHY/PWRSEQ instances, and the start of the DPCS address-block sequence. This chunk only shows the tail instances and should be merged with earlier chunks to understand all replicated blocks.
- The companion address header that maps these register names to offsets is not visible here.
- Runtime consumers that use these macros are outside this header; the actual sequencing for clock enable, reset release, PLL update, DPALT handshakes, panel power, and PWM programming must be researched in driver source files that include this mask header.
