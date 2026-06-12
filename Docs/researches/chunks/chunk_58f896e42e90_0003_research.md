# Chunk Research: chunk_58f896e42e90_0003

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 5346-8120

## Scope

This chunk is a middle slice of the auto-generated Analog Devices ADSP-BF606 register-definition header. It contains C preprocessor definitions only: no functions, structs, typedefs, executable statements, or include-guard boundaries are present in this range.

The slice starts inside the pin-interrupt state/latch definitions and then covers several complete memory-mapped peripheral register blocks: SMC, watchdog, EPPI, PWM, video routing, SWU, SDU, and the beginning of EMAC field definitions. It exports raw register address constants (`REG_*`), bit-position constants (`BITP_*`), bit-mask constants (`BITM_*`), and symbolic enumerated values (`ENUM_*`) for code that configures BF606 hardware registers.

## APIs And Data Defined

- Pin interrupt tail: the chunk starts with remaining `BITM_PINT_PINSTATE_PIQ13` through `PIQ0` masks, then defines the full `PINT_LATCH` bit positions and masks for interrupt latch bits `PIQ31` through `PIQ0`.
- Static Memory Controller: `REG_SMC0_*` addresses cover grant control/status and bank 0-3 control/timing/extended-timing registers. Shared `SMC_*` field macros define bus grant disable/status bits and repeated bank control fields such as burst type, burst clock divisor, flash page size, ARDY control, select control, access mode, enable, read/write setup/access/hold timing, page wait states, idle time, transition time, and pre-access/pre-setup timing.
- Watchdog: `REG_WDOG0_*` and `REG_WDOG1_*` expose control, count, and status registers. Shared `WDOG_CTL` macros expose rollover/expired state and enable-field masks.
- EPPI: `REG_EPPI0_*`, `REG_EPPI1_*`, and `REG_EPPI2_*` define status, horizontal/vertical counters and delays, frame/line dimensions, clock divider, control, frame-sync width/period/delay, interrupt mask, clipping, and secondary control registers. Shared EPPI field macros define status/error bits, count value fields, rich `EPPI_CTL` mode bits and enums, vertical blanking/active field layouts, interrupt masks, clipping thresholds, and `EPPI_CTL2` finish behavior.
- PWM: `REG_PWM0_*` and `REG_PWM1_*` define control/config/status/interrupt/chop/dead-time/sync/timer/delay/channel-control/duty registers for two PWM modules. Shared field macros cover module enable, sync source, external sync, delay counters, software trip, emulation behavior, per-channel chopping/polarity/reference/mode, trip configuration, status, interrupt masks/latches, timers, delays, dead time, sync width, and A/B/C/D high/low duty/control fields.
- Video subsystem: `REG_VID0_CONN` and `VID_CONN` fields define PPI broadcast and PPI transmit connectivity selectors for routing EPPI/PPI streams.
- System Watchpoint Unit: `REG_SWU0_*` through `REG_SWU6_*` define seven SWU instances, each with global control/status and four group slots of control, lower/upper address, ID, count, target, history, and current registers. Shared `SWU_*` field macros define global enable/reset, address error, bandwidth over/under status, group interrupt/match bits, watchpoint control enables, ID masks, counts, bandwidth targets, history, and current bandwidth/count values.
- System Debug Unit: `REG_SDU0_*` defines ID, control, status, memory access, DMA data, message, message set/clear, and group halt registers. Shared SDU field macros expose revision/product/manufacturer IDs, emulator halt, emulation/DMA/core-scan/system-reset controls, reset/halt/error/security/deep-sleep/readiness status, memory access size/autoincrement/read-write control, boot-message flags, resource-init flags, and group halt selectors.
- Ethernet MAC: `REG_EMAC0_*` and `REG_EMAC1_*` define duplicated MAC, MMC counter, IPC checksum, timestamp, and DMA register address blocks. Shared EMAC field macros start at `EMAC_MACCFG` and run through the first `EMAC_MMC_TXIMSK` positions in this chunk, covering MAC configuration, frame filtering, SMI/MDIO addressing and data, flow control, VLAN tag, debug state, interrupt status/mask, MAC address high field, MMC control, RX/TX MMC interrupt fields, and RX MMC interrupt mask fields.

## Control Flow

There is no runtime control flow. The chunk supplies compile-time constants used by board support code, drivers, startup code, diagnostics, and low-level firmware to build or decode memory-mapped register values.

Typical consuming flow is:

1. Code includes `defBF606.h` directly, or includes `cdefBF606.h`/platform selection headers that pull it in.
2. The consumer writes to a `REG_*` address or a typed register accessor derived from the same address map.
3. The consumer combines `BITM_*` masks, `BITP_*` shifts, and `ENUM_*` values to set, clear, poll, or decode a hardware field.

The semantic control encoded by this range is hardware control, not C branching: for example enabling SMC banks, arming watchdogs, choosing EPPI transfer modes and DMA-channel modes, enabling PWM trips and outputs, connecting video PPIs, programming watchpoints/debug events, and configuring EMAC receive/transmit/filter/counter/interrupt behavior.

## State And Data Effects

The header has no local mutable state and performs no reads or writes by itself. Its constants describe mutable BF606 hardware state:

- SMC registers affect external/static memory access timing and bus grant behavior.
- Watchdog registers affect timer enable, expiration, and reset/rollover handling.
- EPPI registers affect video/parallel-port transfer dimensions, timing, sync generation, data packing, FIFO/error interrupting, clipping, and DMA interaction.
- PWM registers affect generated waveforms, channel duty/delay, trip/fault behavior, dead time, interrupt latches, and output enable/polarity.
- VID routing fields affect how PPI transmit paths are connected or broadcast.
- SWU registers affect hardware watchpoint matching, bandwidth monitoring, debug/trace/interrupt generation, and per-group count/target/history state.
- SDU registers affect system debug, reset/halt signaling, debug memory access, DMA debug paths, and boot/status message communication.
- EMAC registers affect MAC mode, frame filtering, PHY-management transactions, flow control, counters, checksum/statistics interrupts, timestamping, and DMA descriptor operation.

Incorrect constants in this chunk generally fail by misprogramming hardware rather than corrupting ordinary process memory. Because the values are used in low-level register writes, a single wrong mask can enable the wrong device behavior or hide a hardware fault.

## Dependencies

- The macro `_ADI_MSK(mask, type)` is defined earlier in this same header. It casts masks to `uint32_t` for C consumers and leaves them uncast for assembler consumers.
- The `uint32_t` type is required for C expansion of `BITM_*` and `ENUM_*` definitions. `cdefBF606.h` includes `<stdint.h>` before including this file; direct C users of `defBF606.h` must also have `uint32_t` available.
- Platform include selection is outside this chunk. `sys/_adi_platform.h` includes `defBF606.h` or `cdefBF606.h` for BF606 targets.
- The `REG_*` constants are raw physical memory-mapped register addresses. Correct use depends on Blackfin/BF60x MMIO access conventions, volatile accesses, privilege/device availability, and any companion `cdefBF606.h` typed register definitions.
- The chunk is generated from Analog Devices hardware metadata. Its macro names and numeric values are an ABI-like API for existing low-level code.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Register addresses, bit positions, masks, and enumerated values must match the BF606 hardware manual exactly.
- Macro spelling is part of the API. Existing code can depend on exact names such as `REG_EMAC0_DMA_RXDSC_ADDR`, `BITM_EPPI_CTL_DLEN`, or `ENUM_PWM_TRIPCFG_TRIP1A_EN`.
- Several modules use repeated instance layouts. SMC banks 0-3, EPPI instances 0-2, PWM instances 0-1, PWM channels A-D, SWU instances 0-6 with groups 0-3, and EMAC instances 0-1 must stay aligned by suffix and offset.
- Some comments appear mechanically generated and contain typos or truncation, such as `EPPI_CTL_BLANKGEN` saying `king Generation`, `Transfer Type ( Operating Mode)`, `FLow`, `Auxilary`, and `Exess`. Consumers should trust the macro names and values over prose comments where comments look malformed.
- Interrupt status, latch, mask, and clear semantics are not encoded in the macros. Driver code must consult the hardware manual for write-one-to-clear, read-to-clear, mask polarity, and ordering requirements.
- The file says it is auto-generated and warns not to make local changes. Manual edits risk divergence from sibling BF607/BF608/BF609 headers and from vendor source metadata.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the `PINT_PINSTATE` mask block. `BITP_PINT_PINSTATE_*` positions and masks for `PIQ31` through `PIQ14` are defined before line 5346.
- The header prologue, include guard, generated-file metadata, `_ADI_MSK`, module-presence macros, and earlier register blocks are outside this chunk.
- The chunk ends in the middle of `EMAC_MMC_TXIMSK`; masks for the TX interrupt mask fields and the remaining EMAC field definitions continue after line 8120.
- Typed register accessors and pointer-style C register definitions are not in this `defBF606.h` chunk; they are likely supplied by `cdefBF606.h` and other BF60x support headers.
- Actual driver/startup code that sequences SMC, EPPI, PWM, SWU, SDU, or EMAC programming is outside this chunk, so reset values, required programming order, and synchronization barriers are not visible here.
