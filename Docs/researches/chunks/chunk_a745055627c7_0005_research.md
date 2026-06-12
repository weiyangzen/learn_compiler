# Chunk Research: chunk_a745055627c7_0005

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 10834-13732

## Scope

This chunk is a generated BF609 register-definition header segment. It contains only preprocessor macros: raw memory-mapped register addresses, bit positions, bit masks, and symbolic field values. There are no functions, structs, declarations with storage, or executable statements.

The range starts in the middle of the `SPI_SLVSEL` field definitions, then covers the tail of common SPI field macros, the DMA channel register map and common DMA fields, ACM0, DMC0, SCB0-SCB11, L2CTL0, SEC0 register addresses, and the beginning of the common `SEC_CCTL` bitfield section. The chunk ends before `SEC_CCTL` is complete.

## APIs and Data Model

The API surface is the macro namespace exported by `defBF609.h`.

- `REG_*` macros expose absolute hardware addresses, for example `REG_DMA0_CFG`, `REG_DMC0_CTL`, `REG_SCB0_ARBR0`, `REG_L2CTL0_CTL`, and `REG_SEC0_GCTL`.
- `BITP_*` macros expose field bit positions for shifting values into place.
- `BITM_*` macros expose typed masks using `_ADI_MSK(..., uint32_t)` in this chunk.
- `ENUM_*` macros expose pre-shifted symbolic values for fields that have named encodings.

Visible register-address families:

- `REG_DMA0_*` through `REG_DMA46_*`: each channel exposes descriptor pointers, start/current addresses, config, 1D/2D counts and modifiers, status, current counts, and bandwidth limit/monitor registers.
- `REG_ACM0_*`: ACM control, timing, status, event status/mask, missed-event status/mask, 16 event-control slots, 16 event-time slots, 16 event-order slots, and two timers.
- `REG_DMC0_*`: DRAM controller control/status, efficiency control, priority/mask, configuration, timing registers, mode/shadow registers, DLL control, pad control, and PHY controls.
- `REG_SCB0_*` through `REG_SCB11_*`: system crossbar arbitration read/write registers plus slave/master count registers. Wider SCBs expose multiple `ARBRn`/`ARBWn` slots; smaller SCBs expose only slot 0.
- `REG_L2CTL0_*`: L2 memory controller control, per-core/system access control, status, priority counters, refresh address, ECC error addresses, and error type/address registers.
- `REG_SEC0_*`: system event controller core interfaces, fault interface, global registers, and 140 source-control/source-status register pairs.

Visible common bitfield families:

- SPI tail: slave-select state/enable masks, received/transmitted word counts and reloads, interrupt masks/clear/set, status, interrupt latch, and latch clear fields.
- DMA: `DMA_CFG`, `DMA_DSCPTR_PRV`, `DMA_STAT`, `DMA_BWLCNT`, and `DMA_BWLCNT_CUR`.
- ACM: `ACM_CTL`, `ACM_TC0`, `ACM_TC1`, `ACM_STAT`, `ACM_EVSTAT`, `ACM_EVMSK`, `ACM_MEVSTAT`, `ACM_MEVMSK`, `ACM_EVCTL`, and `ACM_EVORD`.
- DMC: `DMC_CTL`, `DMC_STAT`, `DMC_EFFCTL`, `DMC_PRIO`, `DMC_PRIOMSK`, `DMC_CFG`, `DMC_TR0`, `DMC_TR1`, `DMC_TR2`, `DMC_MSK`, `DMC_MR`, `DMC_EMR1`, `DMC_EMR2`, `DMC_DLLCTL`, `DMC_PHY_CTL1`, `DMC_PHY_CTL3`, and `DMC_PADCTL`.
- SCB: arbitration slot/slave fields and master/slave interface count fields.
- L2CTL: ECC enable/map controls, per-bank write-disable access controls, ECC/error status, priority counters, refresh address, and error type fields.
- SEC: this chunk starts `SEC_CCTL` fields for lock, NMI enable, wait-for-idle, reset, and enable, but only reaches the first part of the mask/enum definitions.

## Control Flow

There is no C runtime control flow. The only ordering is the generated grouping of register blocks and their common field definitions.

The macros model hardware control flow that drivers will trigger through register writes:

- SPI interrupt handling uses `SPI_IMSK`, `SPI_IMSK_SET`, `SPI_IMSK_CLR`, `SPI_STAT`, `SPI_ILAT`, and `SPI_ILAT_CLR` to enable, observe, latch, and clear events such as transmit/receive finish, start, mode fault, collision, underrun, overrun, and watermark conditions.
- DMA control flow is encoded in `DMA_CFG` fields: enable/disable, read/write direction, descriptor flow mode, trigger wait, outgoing trigger generation, interrupt generation, descriptor fetch size, 1D/2D addressing, and synchronization. `DMA_STAT` reports run-state, FIFO fill, trigger wait, peripheral IRQ, completion IRQ, and error causes.
- ACM control flow schedules ADC-control events through timers, event-enable bits, event order registers, event-complete status, missed-event status, and interrupt masks.
- DMC fields represent DRAM initialization, refresh, power-down, self-refresh, deep-power-down, DLL calibration, timing, mode-register programming, and pad/PHY configuration.
- SCB macros configure/read crossbar arbitration slots and expose how many master/slave interfaces each crossbar instance has.
- L2CTL macros control ECC mapping/disable, bank write protection, refresh accounting, error status, and error address/type capture.
- SEC address macros represent interrupt/event routing through global control, fault management, core pending/active/mask/level/source registers, and per-source control/status pairs.

## State and Invariants

This chunk defines no software-owned state. The mutable state is BF609 hardware state behind the memory-mapped addresses and bitfields.

Important invariants:

- `BITM_*` masks must match their `BITP_*` positions; consumers combine masks and enum values directly when programming registers.
- The visible masks are typed through `_ADI_MSK(..., uint32_t)`, so the file-level definition of `_ADI_MSK` is part of the ABI contract.
- DMA channel address blocks expose a repeated per-channel layout. Each channel has the same logical register set even though the address ranges are not one single contiguous channel-numbered run.
- The DMA common field macros apply to all `REG_DMA<n>_CFG`, `REG_DMA<n>_STAT`, and bandwidth-count registers in this block.
- `DMA_DSCPTR_PRV_DESCPPREV` masks off low alignment bits, while `DMA_DSCPTR_PRV_PDPO` uses bit 0 for previous-descriptor pointer overrun.
- ACM event status and missed-event status comments identify write-one-to-clear fields; writing these masks changes sticky event state.
- DMC configuration/timing/mode fields are hardware bring-up state. The macros expose encodings but do not enforce valid DRAM timing combinations.
- SCB arbitration macros are generic; the valid number of arbitration slots varies by SCB instance and must be inferred from the available `REG_SCB<n>_ARBRm`/`ARBWm` macros or `SLAVES`/`MASTERS` registers.
- L2CTL bank fields consistently enumerate banks 0 through 7 for ECC mapping, ECC disable, write disable, and ECC error reporting.
- SEC source registers are emitted as `SCTL0` through `SCTL139` and `SSTAT0` through `SSTAT139`, with `SCTLn` at the even offset and `SSTATn` at the following offset in each 8-byte source slot.
- The chunk begins and ends inside larger logical sections, so it is not a self-contained definition of either SPI or SEC.

## Dependencies

This chunk depends on file-level definitions outside the requested range:

- `_ADI_MSK` must be defined earlier in `defBF609.h`.
- `uint32_t` must be available before these masks are expanded.
- Register consumers normally use these address macros with pointer casts from companion C-definition headers or with explicit volatile casts in low-level code.
- The hardware meaning of each register depends on BF609 silicon documentation; this header supplies names, addresses, positions, masks, and some named encodings, not access ordering rules or reset values.

Adjacent chunk dependencies are also visible:

- The `SPI_SLVSEL` bit positions and the first `SSEL7` mask/value definitions precede line 10834.
- Other SPI control, FIFO, clock, delay, and transfer-control fields precede this chunk.
- `SEC_CCTL` continues after line 13732, and the rest of SEC common bitfield definitions are outside this chunk.

## Risks

- This is generated hardware-interface material; hand edits can silently break board support code, boot code, drivers, or interrupt setup.
- Because macros are unscoped, name collisions and accidental use of a mask with the wrong register remain possible at compile time.
- SPI mask/set/clear/latch sections reuse some common `ENUM_SPI_*` names and comments refer readers back to `SPI_IMSK`; code must choose masks for the target register rather than assuming enum names are register-local.
- Write-one-to-clear status fields can lose diagnostic information if code writes a broad mask to ACM event or missed-event status registers.
- DMA configuration fields can start transfers, fetch descriptors, generate triggers, and enable interrupts; bad descriptor or size settings can corrupt memory or lock a channel in an error state.
- DMC and L2CTL fields affect external memory and L2 memory behavior. Incorrect timing, ECC, access-control, or initialization values can cause data corruption or boot failure.
- SEC register addresses cover global interrupt/event routing and fault handling. Incorrect writes can mask events, raise events, alter core routing, or disturb fault responses.
- The SEC source register count is large and easy to mishandle with off-by-one generation; this chunk visibly defines 140 source slots, not 128.
- The chunk boundary truncates `SEC_CCTL`; a merged report must not treat the visible `SEC_CCTL` definition as complete.

## Unresolved Cross-Chunk References

- The beginning of `SPI_SLVSEL` and the earlier SPI register field families are in the previous chunk.
- The rest of `SEC_CCTL` and subsequent SEC common register field definitions are in the next chunk.
- File-level prologue material, include guards, feature macros, integer includes, and `_ADI_MSK` are outside this chunk.
- Companion typed pointer macros, if needed by C code, are outside this file segment and likely live in `cdefBF609.h`.
- Reset values, volatile access widths, reserved-bit write rules, required sequencing, and interrupt/source-ID mappings are not fully derivable from this chunk alone.
