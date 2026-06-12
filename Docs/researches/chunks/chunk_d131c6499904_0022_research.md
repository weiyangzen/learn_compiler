# Chunk Research: chunk_d131c6499904_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 52204-54618

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask header. It defines preprocessor constants for hardware register bit fields: every visible API is a `#define` ending in either `__SHIFT` or `_MASK`. There are no functions, structs, enums, global variables, conditionals, or executable statements in this range.

The range contains 2,118 `#define` lines, 17 visible `addressBlock` markers, and 246 register comment markers. It starts with the final mask of `RDPCSTX1_RDPCSTX_PHY_CNTL1`, covers the remainder of the RDPCSTX1 PHY/control field definitions, complete RDPCSTX2 and RDPCSTX3 field blocks, the first HDA/Azalia controller and stream-descriptor blocks, and ends after the shift macro for `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA`.

## APIs And Data Defined

The API surface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field in a hardware register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register families visible in this chunk:

- `RDPCSTX1` tail: the final `PHY_CNTL1` analog-power-stable mask, then `PHY_CNTL2` through `PHY_CNTL17`, fuse registers, load-value registers, scratch registers, `RDPCS_CNTL3`, and PLL update override fields.
- Complete `RDPCSTX2` and `RDPCSTX3` blocks under `dcn_dpcssys_dpcs0_rdpcstx2_dispdec` and `dcn_dpcssys_dpcs0_rdpcstx3_dispdec`. Each instance exposes display PHY/PCS control fields for transmitter enables, clocks, resets, interrupts, SRAM controls, AUX/DPALT control, lane training state, PLL update data, CR address/data access, scratch/spare registers, fuses, and PHY tuning fields.
- Host HDA/Azalia `AZCONTROLLER0` block: CORB/RIRB base addresses, read/write pointers, DMA enables, memory-error and response interrupts, immediate command/response interfaces, DMA position buffer address fields, and wall-clock alias fields.
- HDA endpoint/root/input endpoint 0 immediate-command data/index fields.
- HDA output stream descriptor blocks `AZSTREAM0_0` through `AZSTREAM7_0`. Each stream has control/status, link-position, cyclic-buffer length, last-valid index, FIFO size, format, BDL pointer lower/upper address, and link-position alias fields.
- HDA controller-global block under `dcn_dcec_hda_azcontroller_azdec`: global capabilities/version/payload registers, global control/status, wake/state-change status, interrupt enable/status for streams 0-15 plus controller/global bits, wall clock, stream synchronization, controller-1 CORB/RIRB/immediate-command/DMA-position fields, and the start of endpoint/input-endpoint 1 definitions.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor content is a flat sequence of macro definitions with no `#if`, `#ifdef`, macro functions, or include-time branching inside the requested range.

The only meaningful order is the generated register-map order:

1. Finish the in-progress `RDPCSTX1_RDPCSTX_PHY_CNTL1` register.
2. Continue through the remaining `RDPCSTX1` RDPCS/RDPCSTX PHY and PLL-related registers.
3. Define complete replicated `RDPCSTX2` and `RDPCSTX3` register-field blocks.
4. Define HDA/Azalia controller 0, endpoint/root/input endpoint 0, and output stream 0-7 descriptor fields.
5. Define HDA controller-global fields and begin the controller-1 endpoint/input-endpoint area.

Runtime sequencing, polling, interrupt handling, and register access decisions are implemented by consumers of these macros, not by this header slice.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, mutate driver state, acquire locks, or emit code.

The constants indirectly affect hardware state when included by AMDGPU DCN code and passed to register helper macros. In particular:

- RDPCSTX fields describe state/control bits for DP PHY lanes 0-3, including reset, disable, clock-ready, data-enable, request/ack handshakes, loopback, polarity inversion, term control, rate/width, power state, MPLL enable, DPALT disable/ack, PLL fractional settings, fuses, load values, and SRAM/CR access.
- HDA controller fields describe DMA ring state for CORB/RIRB, immediate codec command issue/response status, wall-clock and DMA position buffers, stream descriptor run/reset/interrupt/status fields, and audio format fields.
- Interrupt enable/status and status-like fields can map to hardware behaviors such as read-only status, clear-on-write, or write-one-to-clear, but those semantics are not encoded in the macro names alone.

## Dependencies

Visible and inferred dependencies:

- The matching offset header `dcn_4_1_0_offset.h` is needed to pair these field definitions with actual MMIO register offsets.
- AMDGPU display register helpers depend on the `__SHIFT` and `_MASK` naming convention to build field updates, extracts, and read-modify-write operations.
- RDPCSTX definitions depend on the DCN/DPCS hardware register contract for DisplayPort PHY/PCS programming and link bring-up.
- HDA/Azalia definitions depend on the HD Audio controller programming model for CORB/RIRB command rings, stream descriptors, immediate command interfaces, DMA position buffers, and interrupts.
- This generated header must remain synchronized with hardware register database generation and with consumer tables that select RDPCSTX and HDA instances.

## Risks And Invariants

- Boundary risk: line 52204 is only the final mask for `RDPCSTX1_RDPCSTX_PHY_CNTL1`; the matching comment, all `__SHIFT` macros, and the preceding masks for that register are before this chunk.
- Boundary risk: line 54618 defines only the `__SHIFT` macro for `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA`; its `_MASK` and the following input-endpoint/root/stream-1 definitions are after this chunk.
- Each field is expected to have a matching `__SHIFT` and `_MASK`. The chunk boundaries intentionally break that invariant for at least the first and last visible registers.
- RDPCSTX1, RDPCSTX2, and RDPCSTX3 are highly repetitive. A single copied bit position or mask from the wrong instance or lane would be hard to spot in review and could program the wrong lane, power state, PLL field, interrupt bit, or fuse/load setting.
- Many masks cover multi-bit fields, such as rates, widths, PLL fractional numerator/denominator values, audio stream format fields, BDL address fields, and stream number fields. Consumers must shift and mask consistently or they can leak adjacent bits.
- HDA controller and stream-descriptor fields include DMA enable/control, ring pointers, interrupt status, and base address fields. Incorrect masks can corrupt command-ring operation, audio stream DMA, or interrupt handling.
- Global HDA interrupt masks expose stream 0-15 bits plus controller/global bits. Confusing per-stream descriptor interrupts with global interrupt aggregation can cause missed or stuck interrupts.
- The header uses global preprocessor names. Including incompatible ASIC-generation shift/mask headers in the same translation unit can create macro redefinition hazards or silently select fields for the wrong register layout.

## Unresolved Cross-Chunk References

- Earlier `RDPCSTX1` definitions, including the beginning of `RDPCSTX1_RDPCSTX_PHY_CNTL1` and prior `RDPCSTX1` control registers, are outside this chunk.
- Later `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA` mask, `AZINPUTENDPOINT1_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_INDEX`, `AZROOT1`, and subsequent HDA stream blocks are outside this chunk.
- File-level include guards, license/header metadata, earlier register families, later register families, and the final `#endif` are outside the requested range.
- Offset macros, base-index macros, register access helpers, and the actual call sites that read/write these fields are not visible here.
- Hardware semantics such as reset values, read/write permissions, side effects, clear-on-write behavior, required delays, and polling order require consumer code or hardware documentation beyond this macro-only slice.
