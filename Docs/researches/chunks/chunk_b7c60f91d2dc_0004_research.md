# Chunk Research: chunk_b7c60f91d2dc_0004

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 8121-10946

## Scope

This chunk is a generated-style Blackfin BF606 hardware register definition slice. It contains only C preprocessor constants: memory-mapped register addresses (`REG_*`), bit positions (`BITP_*`), bit masks (`BITM_*`), and encoded field values (`ENUM_*`). There are no functions, structs, inline accessors, or runtime statements in this range.

The visible register coverage is:

- Tail of EMAC definitions: remaining `EMAC_MMC_TXIMSK`, `EMAC_IPC_RXIMSK`, `EMAC_IPC_RXINT`, timestamp (`EMAC_TM_*`), EMAC DMA bus/status/opmode/interrupt/missed-frame/watchdog/bus-master fields.
- SPORT register address maps for `SPORT0`, `SPORT1`, and `SPORT2`, plus shared field definitions for half SPORT `A` and `B`.
- SPI register address maps for `SPI0` and `SPI1`, plus shared SPI control, FIFO, slave-select, interrupt, status, and latch fields.
- DMA channel address maps for `DMA0` through `DMA46`, plus shared DMA configuration/status/bandwidth fields.
- Opening ACM0 register address map through `REG_ACM0_EVCTL5`; ACM bitfields are not visible in this chunk.

## APIs And Exports

The exported surface is macro-only and intended for bare-metal or low-level runtime code that reads and writes BF606 memory-mapped peripheral registers.

Address macros:

- `REG_SPORT{0,1,2}_*` define three SPORT instances at `0xFFC40000`, `0xFFC40100`, and `0xFFC40200`-based blocks. Each instance has half-port `A` and `B` control/divisor/multichannel/error/status/control2 registers plus primary/secondary TX/RX buffer registers.
- `REG_SPI{0,1}_*` define two SPI instances at `0xFFC40404` and `0xFFC40504`-based blocks. Each instance exposes control, RX/TX control, clock, delay, slave-select, receive/transmit word counters, interrupt mask/set/clear, status, interrupt latch/clear, and FIFO data registers.
- `REG_DMA0_*` through `REG_DMA46_*` define repeated DMA channel register sets. Each channel includes next descriptor, start address, config, X/Y counts and modifiers, current/previous descriptor pointers, current address, status, current X/Y counts, bandwidth limit/current, and bandwidth monitor/current registers.
- `REG_ACM0_*` begins the ACM register map with control, timing, status, event status/mask, missed-event status/mask, and event control registers `EVCTL0` through `EVCTL5`.

Field macros:

- `BITP_*` macros provide shift positions for register fields.
- `BITM_*` macros provide typed `uint32_t` masks through `_ADI_MSK(...)`.
- `ENUM_*` macros provide already-shifted field values for common modes and status encodings.

Important shared field groups include:

- `EMAC_TM_CTL` controls Ethernet timestamping, including PTP address filtering, snapshot type, master/slave and event message timestamping, IPv4/IPv6/PTP-over-Ethernet enables, IEEE 1588 version 2 packet snooping, coarse/fine update mode, timestamp initialization/update/trigger, and timestamp enable.
- `EMAC_DMA_STAT` exposes Ethernet DMA state, including normal/abnormal summaries, TX/RX process-state enumerations, bus/fatal/error interrupts, buffer unavailable/underflow/overflow conditions, and transmit/receive completion.
- `EMAC_DMA_OPMODE` defines receive/transmit store-and-forward, FIFO flush, TX/RX threshold enumerations, start/stop TX/RX, and forwarding of error/undersized frames.
- `SPORT_CTL_A` and `SPORT_CTL_B` define transfer-buffer status, data-error status, direction, primary/secondary enable, gated clock, frame sync behavior, clock edge, operation mode, internal clock, packing, word length, bit order, data type, and primary enable.
- `SPI_CTL`, `SPI_RXCTL`, `SPI_TXCTL`, `SPI_SLVSEL`, `SPI_IMSK`, `SPI_STAT`, and `SPI_ILAT` define SPI mode, multi-I/O, fast mode, flow control, FIFO watermarks, word size, MISO, slave-select behavior, clock polarity/phase, master/slave, receive/transmit counters and initiation, interrupt masks, status bits, and interrupt latch bits.
- `DMA_CFG` defines DMA channel behavior: 1D/2D mode, descriptor ID copy, trigger overrun enable, outgoing trigger source, interrupt source, descriptor fetch size, trigger wait, flow mode, memory/peripheral transfer widths, current/start address selection, synchronization, direction, and enable.
- `DMA_STAT` defines DMA runtime status: trigger wait, FIFO fill level, memory/peripheral bus width, run state, error cause, peripheral IRQ, error IRQ, and done IRQ.

## Control Flow

There is no executable control flow. The effective control model is declarative:

1. Client code selects a `REG_*` address for a hardware register.
2. It composes values using `BITM_*` masks and `ENUM_*` shifted constants, often with `BITP_*` shifts for non-enumerated fields.
3. It writes to or reads from volatile memory-mapped registers through access helpers defined elsewhere.

The macro layout follows peripheral grouping:

- EMAC fields are completed first, continuing from an earlier chunk.
- SPORT instance address maps precede a shared SPORT field section.
- SPI instance address maps precede a shared SPI field section.
- DMA channel address maps precede common DMA field definitions.
- ACM0 address definitions start at the chunk end and continue into the next chunk.

## State And Data Model

The state represented here is hardware state, not C storage:

- EMAC state covers counter interrupts/masks, timestamp configuration/status, DMA engine bus mode, process state, interrupt status, FIFO/descriptor operation, and missed-frame counters.
- SPORT state covers serial port enablement, transfer direction, primary/secondary buffers, multichannel windows, frame sync errors, current channel, and clock/frame-sync muxing.
- SPI state covers peripheral enablement, master/slave operation, transfer sizing, FIFO fill/empty levels, flow-control readiness, slave-select lines, word counters, masked interrupt state, interrupt latch state, and error conditions such as mode fault, collision, underrun, and overrun.
- DMA state covers channel descriptors, current transfer address/counts, 1D/2D transfer configuration, descriptor-chain flow, trigger/interrupt policy, FIFO fill, run phase, bus width, error cause, and bandwidth counters.
- ACM0 state is only visible as register addresses in this chunk; semantics of its fields are unresolved here.

All masks are 32-bit values created through `_ADI_MSK(value,uint32_t)`, so this chunk depends on the file-level definition of `_ADI_MSK` and `uint32_t` availability.

## Dependencies

Direct dependencies visible in this chunk:

- `_ADI_MSK(...)` must be defined earlier in the header or included support headers. Every `BITM_*` and `ENUM_*` value depends on it.
- `uint32_t` must be available before these macros are expanded.
- The address constants assume BF606 memory-map compatibility. Runtime code using them must perform volatile memory access by other means; this chunk does not provide access functions.

Cross-section dependencies:

- `SPORT_CTL_B`, `SPORT_DIV_B`, `SPORT_MCTL_B`, `SPORT_ERR_B`, `SPORT_MSTAT_B`, and `SPORT_CTL2_B` explicitly reuse the common `ENUM_SPORT_*` definitions introduced with the corresponding `SPORT_*_A` sections.
- `SPI_IMSK_CLR`, `SPI_IMSK_SET`, and `SPI_ILAT_CLR` comments point users to common `ENUM_SPI_*` definitions located with `SPI_IMSK`; clear/set/latch registers share bit layout with the base mask definitions.
- DMA channel address maps rely on the common `DMA_CFG`, `DMA_STAT`, and bandwidth field macros that appear after the repeated channel address blocks.

## Risks And Edge Cases

- The chunk begins in the middle of `EMAC_MMC_TXIMSK`; the field positions for higher bits such as VLAN/pause/excess-deferral are not all visible as `BITP_*` here, though their masks are visible. A complete per-file report should merge this with the previous chunk.
- The chunk ends immediately after ACM0 address definitions; ACM0 bit positions, masks, and enumerations are outside this chunk.
- Some comments contain apparent typographical errors inherited from the source, such as `Exess`, `IDP` where UDP is likely intended, `KeDiscard`, `Auxilary`, and inconsistent `WatchDog` spacing. These are documentation risks, not macro-name issues.
- Several status enumerations use zero-valued encodings for meaningful states. Client code must mask before comparison; comparing a raw register value directly to a zero enum can misread unrelated bits.
- Shared enum names can be broad. For example, `ENUM_SPI_TF_LO`/`HI` are defined with interrupt-mask semantics, while `ENUM_SPI_STAT_TF_LO`/`HI` and `ENUM_SPI_ILAT_TF_LO`/`HI` are separate status/latch semantics. Callers should use register-specific enum prefixes where available.
- DMA `FLOW`, `NDSIZE`, `MSIZE`, `PSIZE`, `TRIG`, and `INT` fields are multi-bit fields. Combining enum values without clearing the corresponding `BITM_DMA_CFG_*` mask can leave stale bits.
- Address maps for DMA channels are not contiguous across all channel numbers: visible bases move through several peripheral regions (`0xFFC41000`, `0xFFC05000`, `0xFFC07000`, `0xFFC09000`, `0xFFC0B000`, `0xFFC0D000`, `0xFFC10000`, `0xFFC12000`, `0xFFC14000`). Code must not derive every channel address from one base/stride assumption.
- Register writes can have side effects in hardware, especially status clear, interrupt mask set/clear, FIFO, timestamp update/trigger, DMA enable, and software reset bits. This header does not encode access width, read/write permissions, or write-one-to-clear behavior.

## Unresolved Cross-Chunk References

- The definition of `_ADI_MSK` and any include guards, type includes, or processor-family conditionals are outside this line range.
- The EMAC register address block and earlier EMAC field definitions are outside this chunk; this chunk only sees the tail of EMAC MMC/IP checksum/timestamp/DMA fields.
- `EMAC_MMC_TXIMSK` begins before line 8121, so its complete field list must be reconstructed with the previous chunk.
- The ACM0 register field macros must be in a later chunk; only `REG_ACM0_*` addresses are visible here.
- Any final `#endif` or file-level compatibility aliases are outside this chunk.
