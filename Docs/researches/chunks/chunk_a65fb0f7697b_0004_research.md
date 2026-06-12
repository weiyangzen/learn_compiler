# Chunk Research: chunk_a65fb0f7697b_0004

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`  
Line range: 8121-10946

## Scope

This chunk is a generated-style BF607 hardware register definition slice. It contains preprocessor constants only: register addresses, bit positions, bit masks, and enumerated field values for the tail of EMAC definitions, SPORT0-2, SPI0-1, DMA0-46, common DMA fields, and the beginning of ACM0 register addresses.

Within this range there are about 2,205 `#define` entries: 933 `REG_*` address aliases, 444 `BITP_*` bit-position aliases, 449 `BITM_*` masks, and 379 `ENUM_*` field values. There are no C functions, types, storage objects, inline assembly blocks, or conditional compilation blocks visible in the chunk.

## APIs And Data Defined

- EMAC continuation: line 8121 starts inside `EMAC_MMC_TXIMSK`, so the chunk inherits that register section from the previous slice. It then defines full `EMAC_IPC_RXIMSK`, `EMAC_IPC_RXINT`, `EMAC_TM_*`, and `EMAC_DMA_*` bitfield APIs.
- EMAC IPC receive counters expose masks and interrupt latches for IPv4/IPv6, UDP, TCP, and ICMP good/error frame and octet counters.
- EMAC timestamp definitions expose PTP/time-stamp control fields (`TSENA`, `TSINIT`, `TSUPDT`, `TSTRIG`, protocol filtering, rollover mode), subsecond/nanosecond/target-time fields, timestamp status flags, and PPS control.
- EMAC DMA definitions expose bus mode, status, operating mode, interrupt enable, missed-frame, receive watchdog, and bus-mode status fields. Enumerations model transmit/receive DMA process states, threshold sizes, normal/abnormal interrupt classes, and buffer error conditions.
- SPORT address aliases cover `REG_SPORT0_*`, `REG_SPORT1_*`, and `REG_SPORT2_*` for half SPORT A and B control, divisor, multichannel control, channel-select registers, error/status/control2 registers, and primary/secondary TX/RX data buffers.
- Common SPORT bit APIs define both suffix-specific and generic aliases for half A (`BITP_SPORT_CTL_A_*` plus `BITP_SPORT_CTL_*`, and corresponding masks), while half B has `*_B` bit positions/masks and comments pointing users back to the common `ENUM_SPORT_*` values.
- SPORT enumerations cover primary/secondary FIFO status, data error state, RX/TX direction, secondary channel enable, gated clock, transmit-finish interrupt behavior, frame-sync polarity/timing/source, clock edge/source, I2S versus DSP/multichannel mode, packing, bit order, companding/right-justify data type, multichannel packing DMA, multichannel enable, and control2 clock/frame-sync muxing.
- SPI address aliases cover `REG_SPI0_*` and `REG_SPI1_*` control, RX/TX control, clock/delay, slave-select, word counters/reloads, interrupt mask clear/set, status, interrupt latch/clear, and FIFO data registers.
- SPI bit APIs cover module control (`MIOM`, fast mode, flow control, bit order, word size, MISO, slave-select behavior, clock polarity/phase, open-drain, master/slave, enable), RX/TX FIFO watermarks and data-request thresholds, word-counter enables, transfer initiation, delay/baud/count fields, slave-select inputs/enables, interrupt masks, status flags, and interrupt latch clearing.
- DMA address aliases cover DMA channels 0 through 46. Each channel exposes the same register set: `DSCPTR_NXT`, `ADDRSTART`, `CFG`, `XCNT`, `XMOD`, `YCNT`, `YMOD`, `DSCPTR_CUR`, `DSCPTR_PRV`, `ADDR_CUR`, `STAT`, `XCNT_CUR`, `YCNT_CUR`, `BWLCNT`, `BWLCNT_CUR`, `BWMCNT`, and `BWMCNT_CUR`.
- DMA channel base addresses are grouped, not one contiguous flat block: DMA0-9 begin at `0xFFC41000`, DMA10-12 at `0xFFC05000`, DMA13-20 at `0xFFC07000`, DMA21-28 at `0xFFC09000`, DMA29-32 at `0xFFC0B000`, DMA33-34 at `0xFFC0D000`, DMA35-37 at `0xFFC10000`, DMA38-41 at `0xFFC12000`, and DMA42-46 at `0xFFC14000`.
- Common DMA bit APIs define `DMA_CFG`, `DMA_DSCPTR_PRV`, `DMA_STAT`, `DMA_BWLCNT`, and `DMA_BWLCNT_CUR` fields. Enumerations cover descriptor flow modes, 1D/2D addressing, trigger/interrupt generation, transfer sizes, read/write direction, enable state, FIFO fill, bus widths, run state, and error causes.
- The chunk ends by opening the ACM register section and defining only the first ACM0 address aliases through `REG_ACM0_EVCTL5`; ACM bitfield definitions are outside this range.

## Control Flow

There is no executable control flow in this chunk. The C preprocessor makes these constants available to code that includes `defBF607.h`; all runtime behavior occurs in external code that reads or writes the memory-mapped addresses using these macros.

The hardware control flow implied by the constants is still visible:

- EMAC timestamp state is driven by control bits that initialize, update, trigger, and enable PTP time stamping. Status bits report target-time reached, timestamp overflow, auxiliary snapshot trigger/miss, and target programming errors.
- EMAC DMA operation is controlled by start/stop transmit and receive bits, threshold settings, store-and-forward controls, interrupt enables, and DMA process state fields.
- SPORT operation is configured through paired half-port A/B controls. Code using these definitions enables primary/secondary channels, chooses TX/RX direction, establishes clocks/frame sync, optionally enables multichannel windows, then monitors data and frame-sync error status.
- SPI operation is configured through module control, RX/TX controls, word counters, FIFO thresholds, slave select, and interrupt masks. Status and latch definitions expose the transfer lifecycle: start, FIFO movement, finish, collision, mode fault, underrun/overrun, and urgent watermark events.
- DMA channels are configured by writing descriptor pointers/counts/modifiers and `DMA_CFG`; state is observed in `DMA_STAT`, current descriptor/address/count registers, and bandwidth limit/monitor counters.

## State And Data Effects

- The chunk itself has no mutable C state. Its constants name external memory-mapped peripheral state in the BF607 address space.
- `REG_*` macros are raw numeric addresses, not typed pointers. Callers must apply the correct volatile access mechanism elsewhere; this header does not enforce width, volatility, alignment, or read/write permissions.
- `BITP_*` constants encode shift positions. `BITM_*` constants encode masks using `_ADI_MSK(..., uint32_t)`, so this slice depends on a prior definition of `_ADI_MSK` and availability of `uint32_t`.
- `ENUM_*` constants are pre-shifted field values, usually intended to be ORed into register writes after clearing the associated `BITM_*` field.
- Several status and clear/set registers represent hardware side effects: SPI `IMSK_CLR`, `IMSK_SET`, and `ILAT_CLR`; EMAC/DMA status flags; and DMA current pointer/count registers may be read-only, write-one-to-clear, self-clearing, or hardware-updated depending on the BF607 register semantics. The macro names do not encode those access rules.
- SPORT and SPI definitions duplicate field shapes across instances. The address aliases distinguish hardware instances, while common `BITM_`/`ENUM_` definitions let driver code share register manipulation logic.
- DMA channel addresses share a repeated `0x80` stride inside each local channel group, with per-channel register offsets repeating inside each block. Code can use this regularity, but this header exposes only explicit per-channel macros.

## Dependencies

- Earlier lines of `defBF607.h` must define `_ADI_MSK` and include or otherwise make `uint32_t` available. Every `BITM_*` and `ENUM_*` macro in this chunk depends on that.
- The line range starts mid-`EMAC_MMC_TXIMSK`; the section header and first bit definitions for that register are in the previous chunk.
- Hardware driver code must provide volatile memory-mapped I/O helpers or pointer casts. This header only supplies numeric constants.
- Correct interpretation depends on the Analog Devices BF607 memory map and register reference. The comments provide short descriptions but not full reset values, access modes, ordering requirements, or required programming sequences.
- SPORT half-B comments explicitly reference the common `ENUM_SPORT_*` definitions colocated with half-A definitions in this same chunk.
- SPI `IMSK_CLR`, `IMSK_SET`, `ILAT`, and `ILAT_CLR` comments reference common `ENUM_SPI_*` values from `SPI_IMSK`; consumers must understand that the same bit positions are intentionally reused across related interrupt registers.
- ACM0 register addresses at the end depend on later chunks for ACM bit positions, masks, and enumerations.

## Risks And Invariants

- Address constants are ABI-level hardware contracts. An incorrect `REG_*` value can redirect a driver write to a different peripheral or reserved address.
- The repeated DMA channel block is high-risk for copy/paste or generator errors because the register names are nearly identical while the base address groups change.
- `_ADI_MSK` wrapping makes the mask type explicit, but consumers may still combine these with narrower or signed integer temporaries. Driver code should preserve 32-bit unsigned semantics.
- Some comments contain apparent spelling issues inherited from the source, such as `Auxilary`, `Exess`, `IDP`, and `KeDiscard`. These should not be treated as semantic differences unless cross-checked against the hardware manual.
- `BITP_*`, `BITM_*`, and `ENUM_*` names for related fields are not always perfectly symmetrical. For example, half-A SPORT definitions have both generic and `_A` aliases, while half-B definitions rely on shared `ENUM_SPORT_*` names.
- Register side effects are not visible from these macros. In particular, clear/set/latch/status registers should not be manipulated by generic read-modify-write code without consulting the hardware rules.
- The chunk contains no include guard context. Any generated-report consumer should treat this as part of the larger guarded header rather than a standalone include.
- Line 10946 cuts after `REG_ACM0_EVCTL5`; a per-file report must not infer that the ACM0 register set is complete from this chunk alone.

## Unresolved Cross-Chunk References

- The beginning of `EMAC_MMC_TXIMSK` is before line 8121, so this chunk cannot fully describe that register's field list.
- Earlier file context is needed for the header guard, type includes, `_ADI_MSK`, and any device-family comments or generation provenance.
- Later chunks are needed for the rest of ACM0 and any additional ACM instances or shared ACM bitfield definitions.
- Code that uses these constants is outside this chunk; no local evidence shows which register APIs are actually consumed by newlib/libgloss startup, board support, or device drivers.
- The full hardware access semantics, reset values, reserved-bit behavior, and required write ordering must be resolved from the BF607 hardware reference, not from this header slice.
