# Chunk Research: chunk_d66232b56fa0_0004

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 8172-10833

## Scope

This chunk is a register-definition slice from the BF608 hardware header. It contains only preprocessor constants: memory-mapped register addresses (`REG_*`), bit positions (`BITP_*`), bit masks (`BITM_*`), and enumerated field values (`ENUM_*`). There are no C functions, structs, or executable statements in this range.

The chunk begins inside the PWM register field-definition area and ends inside the SPI slave-select field-definition area, so both boundaries depend on adjacent chunks for complete peripheral coverage.

## APIs and Macro Surface

### PWM tail, lines 8172-8351

The chunk starts at `PWM_ACTL` field definitions and covers channel A-D output control and duty-count registers:

- `PWM_ACTL`, `PWM_BCTL`, `PWM_CCTL`, and `PWM_DCTL` expose high/low pulse-position fields, crossover enable, and high/low-side output-disable bits.
- `ENUM_PWM_SYM_*`, `ENUM_PWM_ASYM_*`, `ENUM_PWM_LEFT_*`, and `ENUM_PWM_RIGHT_*` are defined with `PWM_ACTL` and reused by B/C/D control comments.
- `PWM_AH0/AH1/AL0/AL1`, `PWM_BH0/BH1/BL0/BL1`, `PWM_CH0/CH1/CL0/CL1`, and `PWM_DH0/DH1/DL0/DL1` define 16-bit duty count masks.

### Video subsystem, lines 8354-8383

Defines `REG_VID0_CONN` at `0xFFC1D000` and shared `VID_CONN` bitfields for routing/broadcast control:

- Broadcast bits for PPI0, PPI1, and PPI2.
- Four-bit connectivity fields for `PPI2TX`, `PPI1TX`, `PPI0TX`, `PVP0IN`, and `PIXC0IN`.

### System Watchpoint Unit, lines 8386-8776

Defines register address blocks for `SWU0` through `SWU6`, each with the same four-watchpoint layout:

- Global registers: `GCTL`, `GSTAT`.
- Per-watchpoint registers: `CTLn`, `LAn`, `UAn`, `IDn`, `CNTn`, `TARGn`, `HISTn`, `CURn`.

Shared `SWU_*` field macros cover:

- `SWU_GCTL`: global reset and enable.
- `SWU_GSTAT`: address error, bandwidth over/under target flags for groups 0-3, interrupt status, and match status.
- `SWU_CTL`: actions for bandwidth limits, burst-length count mode, bandwidth/count/trace/trigger/interrupt/debug enables, locked/secure/ID comparisons, address comparison mode, direction, and per-watchpoint enable.
- `SWU_ID`, `SWU_CNT`, `SWU_TARG`, `SWU_HIST`, and `SWU_CUR`: identity masks, count values, bandwidth targets, historic bandwidth windows, and current bandwidth/count.

### System Debug Unit, lines 8778-8911

Defines `SDU0` registers:

- Identification/control/status: `IDCODE`, `CTL`, `STAT`.
- Memory access: `MACCTL`, `MACADDR`, `MACDATA`.
- DMA access: `DMARD`, `DMAWD`.
- Message and halt controls: `MSG`, `MSG_SET`, `MSG_CLR`, `GHLT`.

Shared `SDU_*` field macros cover revision/product/manufacturer ID, emulator halt selection, emulation event enable, DMA enable, core scan path enable, system reset, core halt/reset status, DMA FIFO/read/write readiness, memory access size and direction, boot-code message flags, resource initialization flags, and group halt master/slave selectors.

### Ethernet MAC, lines 8913-10067

Defines two mirrored Ethernet MAC register maps, `EMAC0` at `0xFFC20000` and `EMAC1` at `0xFFC22000`. Each map includes:

- MAC configuration/filtering and SMI/MDIO registers.
- MAC address registers.
- MMC control, RX/TX counters, RX/TX interrupt and mask registers.
- Error/statistics counters for CRC, alignment, runt, jabber, FIFO overflow, watchdog, collision, carrier, underflow, pause, VLAN, frame-size buckets, and good/bad frame/octet totals.
- IPC checksum offload counters and masks.
- IEEE 1588-style timestamp registers for seconds/nanoseconds, addend, target time, auxiliary timestamp, PPS interval, and PPS width.
- DMA registers for bus mode, poll demand, descriptor addresses, status, operation mode, interrupt enable, missed frame accounting, receive watchdog, SCB bus mode/status, current descriptors, and current buffers.

Shared `EMAC_*` field macros cover:

- `EMAC_MACCFG`: transmitter/receiver enable, duplex/speed, loopback, checksum offload, retry/backoff/deferral controls, jabber/watchdog behavior, jumbo frames, and inter-frame gap.
- `EMAC_MACFRMFILT`: receive filtering modes, promiscuous mode, multicast/hash filtering, broadcast disable, source/destination address inversion, and receive-all.
- `EMAC_SMI_ADDR`/`SMI_DATA`: MDIO/SMI register, PHY address, clock range, read/write/busy state, and 16-bit data.
- `EMAC_FLOWCTL`, `VLANTAG`, `DBG`, `ISTAT`, and `IMSK`: pause-frame control, VLAN tag comparison, FIFO/debug state, and interrupt bits/masks.
- MMC and IPC registers: counter reset/stop/rollover controls, RX/TX counter interrupt bits, RX/TX interrupt masks, and checksum-offload interrupt/mask bits.
- Timestamp registers: timestamp enable/update/init/addend/rollover/snapshot controls, subsecond/nanosecond fields, target time, high seconds, status, and PPS command/frequency control.
- DMA registers: software reset and arbitration (`DMA_BUSMODE`), interrupt/error/process state (`DMA_STAT`), RX/TX start and threshold/store-and-forward controls (`DMA_OPMODE`), interrupt enable mirrors (`DMA_IEN`), missed-frame counters, RX watchdog, SCB burst/outstanding-request controls, and SCB bus active status.

### Serial ports, lines 10069-10552

Defines three SPORT register maps, `SPORT0`, `SPORT1`, and `SPORT2`, each with half-port A and B address blocks:

- Control/divisor/multichannel control registers.
- Channel-select registers `CS0` through `CS3`.
- Error and multichannel status registers.
- Control 2 registers.
- Primary and secondary TX/RX buffer registers.

Shared SPORT field macros cover:

- `SPORT_CTL_A` plus unqualified aliases (`BITP_SPORT_CTL_*`, `BITM_SPORT_CTL_*`) for A-half control fields: primary/secondary buffer status, data error status, transfer direction, secondary and primary enable, gated clock, transmit-finish interrupt, frame sync edge/polarity/timing, clock edge/source, I2S vs serial multichannel mode, packing, word length, bit order, and data type.
- `SPORT_DIV_A`: frame-sync and clock divisors.
- `SPORT_MCTL_A`: multichannel window offset/size, frame delay, packing DMA enable, and multichannel enable.
- `SPORT_ERR_A`: frame sync and data error status/mask fields.
- `SPORT_MSTAT_A`: current multichannel number.
- `SPORT_CTL2_A`: clock and frame-sync mux selection.
- B-half versions of the same fields (`SPORT_CTL_B`, `SPORT_DIV_B`, `SPORT_MCTL_B`, `SPORT_ERR_B`, `SPORT_MSTAT_B`, `SPORT_CTL2_B`) mostly reuse the common `ENUM_SPORT_*` values defined with the A-half fields.

### SPI opening, lines 10554-10833

Defines two SPI register maps, `SPI0` and `SPI1`, each with:

- Core control, RX/TX control, baud clock, delay, slave-select, RX/TX word counts and reloads.
- Interrupt mask, mask-clear, mask-set, status, masked interrupt latch, latch clear.
- RX and TX FIFO data registers.

Shared SPI field macros in this chunk cover:

- `SPI_CTL`: start-on-MOSI, multiple-I/O mode (disabled/dual/quad), fast mode, flow-control watermark/polarity/channel/enable, bit order, word size, MISO enable, slave-select polarity/control, clock polarity/phase, open-drain mode, protected slave select, master/slave mode, and module enable.
- `SPI_RXCTL`: receive FIFO urgent/regular watermarks, overrun behavior, receive data request thresholds, receive word counter enable, transfer initiate, and receive enable.
- `SPI_TXCTL`: transmit FIFO urgent/regular watermarks, underrun behavior, transmit data request thresholds, transmit word counter enable, transfer initiate, and transmit enable.
- `SPI_CLK`: 16-bit baud-rate field.
- `SPI_DLY`: clock lead/lag extension bits and 8-bit transfer stop delay.
- `SPI_SLVSEL`: begins slave-select input and enable field definitions but is incomplete in this chunk.

## Control Flow

There is no runtime control flow. The file provides declarative constants for client code, assembly, or low-level drivers to compose register reads/writes. Hardware state transitions are implied by fields such as enable/reset/start/stop bits, interrupt masks, FIFO watermarks, and status flags, but this chunk does not implement those transitions.

## State Model

The represented state is hardware register state:

- Configuration state: PWM pulse mode, VID routing, SWU watchpoint modes, SDU debug controls, EMAC MAC/DMA modes, SPORT serial format, and SPI bus format.
- Runtime status state: SWU match/bandwidth/interrupt flags, SDU halt/error/readiness flags, EMAC MAC/MMC/DMA/debug/timestamp status, SPORT buffer/error/multichannel status, and SPI FIFO/request/transfer state.
- Counters and accumulators: PWM duty counts, SWU counters and bandwidth windows, EMAC packet/octet/error counters, timestamp seconds/nanoseconds, DMA missed-frame counters, SPORT multichannel current channel, and SPI word counts.
- Data windows: SPORT primary/secondary TX/RX buffers, SPI FIFOs, SDU MAC/DMA data access registers, and EMAC descriptor/current-buffer address registers.

## Dependencies

- All masks depend on `_ADI_MSK(value,uint32_t)`, and therefore on the earlier header infrastructure that defines `_ADI_MSK` and includes or defines `uint32_t`.
- Register address macros are BF608-specific memory-map constants. Correct use depends on volatile memory-mapped I/O accessors elsewhere; this chunk only supplies numeric addresses.
- Shared enumeration groups are intentionally reused across sibling registers:
  - `ENUM_PWM_*` values are defined under `PWM_ACTL` and referenced by `PWM_BCTL`, `PWM_CCTL`, and `PWM_DCTL`.
  - `ENUM_SPORT_*` values are defined primarily under A-half SPORT fields and referenced by B-half comments.
  - `EMAC_*` shared field definitions apply to both `EMAC0` and `EMAC1`.
  - `SPI_*` shared field definitions apply to both `SPI0` and `SPI1`.
- SPORT and SPI data movement depends on DMA/FIFO and interrupt infrastructure defined elsewhere in the full header or surrounding codebase.

## Risks and Notes

- Boundary incompleteness: the chunk starts after earlier PWM registers and ends before the complete `SPI_SLVSEL` macro family. A merged report must reconcile both neighboring chunks.
- Macro-only API: there is no type safety. Callers can combine incompatible masks or write fields to the wrong instance unless higher-level wrappers enforce register/field pairing.
- Naming reuse can be confusing: unqualified SPORT aliases (`BITP_SPORT_CTL_*`, `BITM_SPORT_CTL_*`) coexist with `SPORT_CTL_A` and `SPORT_CTL_B` names; comments indicate shared enums rather than duplicating every enum for B-half registers.
- Some field comments have minor textual artifacts or typos visible in this chunk, such as `KeDiscard` in `ENUM_SPI_RXCTL_DISCARD` and repeated "Registers Registers" section wording. These appear to be generated-header comment issues rather than macro-value issues.
- Hardware-side semantics are not fully derivable from this header. For example, clear-on-write status behavior, reset values, required write ordering, and volatile access width are not specified here.
- EMAC has many counters and status bits with likely side effects on read/write in hardware. This chunk does not indicate whether counters saturate, roll over, clear on read, or require MMC control sequencing.
- SWU, SDU, EMAC DMA, SPORT, and SPI expose enable/start/reset bits. Incorrect sequencing by consumers can affect live hardware state, but this chunk does not provide sequencing helpers.

## Unresolved Cross-Chunk References

- Earlier chunk: PWM register addresses and earlier PWM field groups precede line 8172. This chunk only contains the tail of the PWM field definitions.
- Earlier chunk: `_ADI_MSK`, integer type setup, include guards, and any top-level compatibility aliases are outside this range.
- Later chunk: `SPI_SLVSEL` continues after line 10833 with the rest of `SSEL7`, `SSEL6` through `SSEL1`, and `SSE*` masks/enumerations.
- Later chunk: SPI status, interrupt, FIFO, word-count, and any alias definitions after `SPI_SLVSEL` are not visible here.
- Merged context should confirm whether later aliases map peripheral names to DMA channels or legacy register names for EMAC, SPORT, and SPI.
