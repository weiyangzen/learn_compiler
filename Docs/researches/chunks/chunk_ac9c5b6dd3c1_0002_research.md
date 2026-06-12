# Chunk Research: chunk_ac9c5b6dd3c1_0002

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 2635-5345

## Scope

This chunk is part of an auto-generated Analog Devices ADSP-BF606 register definition header. It contains C preprocessor constants only: memory-mapped register addresses, bit positions, bit masks, and enumerated field values. It does not define functions, structs, inline routines, or executable control flow.

The chunk starts in the middle of the `TIMER_RUN_CLR` bitfield block and ends in the middle of the `PINT_PINSTATE` bitfield block. The complete header context, include guard, `_ADI_MSK` helper, and module availability macros are outside this line range.

## APIs and Exports

The public API surface in this chunk is a set of `#define` names intended for low-level firmware, board support code, startup code, and device drivers targeting ADSP-BF606 memory-mapped peripherals.

Macro families visible in this chunk:

- `REG_*`: absolute memory-mapped register addresses.
- `BITP_*`: bit position constants for fields within registers.
- `BITM_*`: typed bit masks constructed through `_ADI_MSK(mask, type)`.
- `ENUM_*`: named legal values for multi-value or boolean bitfields.

Peripheral address exports covered here include:

- `REG_CRC0_*` and `REG_CRC1_*` for CRC units at `0xFFC01C00` and `0xFFC01D00`.
- `REG_TWI0_*` and `REG_TWI1_*` for two-wire interfaces at `0xFFC01E00` and `0xFFC01F00`.
- `REG_UART0_*` and `REG_UART1_*` for UARTs at `0xFFC02000` and `0xFFC02400`.
- `REG_PORTA_*` through `REG_PORTG_*` for GPIO/port controllers from `0xFFC03000` through `0xFFC0337C`.
- `REG_PADS0_*` for pads controller registers near `0xFFC03404`.
- `REG_PINT0_*` through `REG_PINT5_*` for pin interrupt controllers from `0xFFC04000` through `0xFFC04524`.

Register field exports covered here include:

- Timer control/status aliases: run clear, stop configuration, interrupt masks/latches, trigger masks/enables, error type, and `TIMER_TMR_CFG` mode/control fields.
- CRC fields: control, interrupt enable/set/clear, status, and revision ID fields.
- TWI fields: clock divider, global control, slave control/status/address, master control/status/address, interrupt status/mask, FIFO control/status, and 8-bit TX/RX data masks.
- UART fields: revision ID, control, status, scratch, clock rate, interrupt masks/set/clear, receive/transmit buffers, transmit address/insert pulse, shift registers, and TX/RX counters.
- GPIO port fields: function enable, data, direction, input enable, mux, toggle, polarity, lock, and revision ID.
- Pads fields: EMAC/PTP clock selection, TWI voltage selection, and port hysteresis.
- Pin interrupt fields: mask set/clear, request, assignment, edge set/clear, invert set/clear, and the beginning of pin state.

## Control Flow

There is no runtime control flow. The only "flow" is compile-time macro substitution:

1. Client code includes `defBF606.h`.
2. The preprocessor exposes register address constants and bitfield helpers.
3. C or assembly code combines `REG_*` addresses with `BITM_*` and `ENUM_*` values to read, write, set, clear, or poll hardware registers.

The generated layout is organized by hardware module. For repeated peripherals, the file first defines concrete instances, such as `CRC0`/`CRC1`, `TWI0`/`TWI1`, `UART0`/`UART1`, `PORTA` through `PORTG`, and `PINT0` through `PINT5`; then it defines shared register bit layouts using module-generic prefixes like `CRC_*`, `TWI_*`, `UART_*`, `PORT_*`, and `PINT_*`.

## State and Side Effects

This chunk does not allocate or mutate software state. Its constants describe hardware state and hardware side effects when used by clients:

- Timer aliases such as `TIMER_RUN_CLR`, `TIMER_STOP_CFG_SET`, and `TIMER_STOP_CFG_CLR` imply write-to-set/write-to-clear register behavior for timer run/stop control bits.
- Interrupt mask, latch, request, status, and clear registers expose hardware state that may change asynchronously due to device activity.
- TWI, UART, CRC, GPIO, pads, and PINT registers represent memory-mapped hardware state. Reads may observe changing peripheral state; writes may start transfers, acknowledge/clear interrupts, toggle GPIOs, change muxing, or alter interrupt detection polarity.
- Some registers expose set/clear aliases rather than ordinary read-modify-write fields. Driver code must use the intended alias register to avoid modifying unrelated bits.

## Dependencies

The visible macros depend on definitions and conventions outside this chunk:

- `_ADI_MSK(mask, type)` is defined earlier in the file. In C it casts masks to `uint16_t` or `uint32_t`; in assembly it leaves masks uncast.
- The `uint16_t` and `uint32_t` type names must be available to C consumers before or through the broader include chain.
- The include guard, MISRA diagnostic pragmas, and generated-header module markers are outside this chunk.
- Correct use depends on the ADSP-BF606 hardware memory map. These constants are not portable across Blackfin variants unless their generated headers define identical names and values.
- Higher-level register-access macros, volatile pointer helpers, or MMIO read/write routines are not defined in this chunk.

## Module Notes

Timer material in this chunk completes part of the timer register field catalog. It includes bit positions and masks for timer run clear and stop-mode aliases, data/status interrupt masking and latching, trigger input/output fields, per-timer error type fields, and `TIMER_TMR_CFG` fields for emulation behavior, broadcast period/width/delay, output disable, input source, clock source, polarity, slave trigger behavior, interrupt mode, and timer mode.

CRC material defines two instance address blocks and shared bit layouts. The control register covers compare/polynomial/result mirroring, FIFO data select, byte/word/bit transformations, stall behavior, auto-clear behavior, operation mode, and block enable. Interrupt and status fields cover data-count expiration and compare errors, with additional status bits for FIFO, lookup completion, intermediate result ready, output buffer ready, and input buffer ready.

TWI material defines two address blocks and shared bit layouts for master and slave operation. The fields cover SCL clock high/low periods, SCCB compatibility, module enable, prescale, slave general-call matching, ACK/NAK generation, slave transmit data validity, master start/stop/restart, fast mode, master data-count semantics, lost arbitration, bus busy, FIFO status, and interrupt masks.

UART material defines two address blocks and shared bit layouts for enable/mode control, parity, stop bits, word length, loopback, IrDA, DMA error mode, TX/RX state, break/framing/parity/overrun errors, FIFO fill status, interrupt masks, and byte-sized data access fields.

PORT material defines repeated bit masks for 16 GPIO pins per port register, plus two-bit mux selectors per pin in `PORT_MUX`. Register groups are repeated for `PORTA` through `PORTG` with the same layout and different base addresses.

PADS material exposes small board-level electrical configuration fields for EMAC/PTP clock source selection, TWI voltage selection, and hysteresis enables for ports A through G.

PINT material defines six pin interrupt controller address blocks and shared fields for 32 pin-interrupt queue bits. It includes mask set/clear, request, assignment group selectors, edge set/clear, invert set/clear, and the first part of pin-state bit masks.

## Risks

- Because this file is generated, manual edits to constants are high risk. A changed numeric value can silently misconfigure hardware.
- Macro names are the ABI for low-level board code. Renaming or removing them can break firmware even if no C symbol table changes.
- `_ADI_MSK` casts masks to fixed-width integer types in C. Combining `uint16_t` and `uint32_t` masks without care can produce truncation or promotion surprises in client expressions.
- Many registers represent asynchronous hardware state. Generated masks do not encode read-only, write-only, write-one-to-clear, or write-one-to-set semantics beyond comments and naming.
- `PORT_MUX` uses two-bit fields per pin while most other port registers use one bit per pin. Treating all port masks as single-bit fields would be incorrect.
- The repeated PINT and PORT bit definitions are mechanically similar. Copy/paste use in drivers can accidentally apply the right bit mask to the wrong peripheral instance address.
- The line range cuts through two bitfield blocks. A merged report must avoid treating this chunk alone as a complete definition of `TIMER_RUN_CLR` or `PINT_PINSTATE`.

## Unresolved Cross-Chunk References

- Lines before 2635 contain the start of the timer module, including the `TIMER_RUN_CLR` block header and `BITP_TIMER_RUN_CLR_TMR00`. This chunk starts at `BITP_TIMER_RUN_CLR_TMR01`.
- Earlier chunks contain the header prologue, `_ADI_MSK` definition, include guard, module presence macros, and register sections before this timer slice.
- Lines after 5345 continue the `PINT_PINSTATE` masks for lower-numbered pin interrupts and likely continue with additional PINT fields such as latch handling and later peripheral modules.
- The final per-file report needs to reconcile this chunk with neighboring chunks to describe the complete `defBF606.h` register map and confirm whether any module sections or closing preprocessor conditionals appear later in the file.
