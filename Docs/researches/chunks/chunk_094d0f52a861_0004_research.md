# Chunk Research: chunk_094d0f52a861_0004

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 8172-10833

## Scope

This chunk is a generated-style Blackfin BF609 hardware register-definition header segment. It contains C preprocessor constants only: no functions, structs, storage, conditionals, loops, or executable statements are defined in this range.

The range defines 2,095 macros: 629 `REG_*` memory-mapped register addresses, 620 `BITP_*` bit-position constants, 607 `BITM_*` bit masks, and 239 `ENUM_*` field values. These macros form a compile-time API for low-level code that programs BF609 peripheral registers through MMIO addresses and bitfields.

The slice begins at the `PWM_ACTL` field definitions after earlier PWM timer/delay definitions, then covers video routing, system watchpoint/debug units, Ethernet MAC, SPORT serial ports, and the start of SPI field definitions. It ends inside the `SPI_SLVSEL` register field enumeration.

## APIs And Register Families

The public API is the macro namespace exported by this header:

- `PWM_*` definitions at lines 8173-8351 cover PWM channel A/B/C/D control and duty-cycle registers. `PWM_ACTL` defines the common `ENUM_PWM_*` pulse-mode, crossover, and high/low-side output values; `PWM_BCTL`, `PWM_CCTL`, and `PWM_DCTL` reuse those common enumerations. Per-channel `AH/AL/BH/BL/CH/CL/DH/DL` registers expose 16-bit asserted/de-asserted duty counts.
- `REG_VID0_CONN` and `VID_CONN` field macros at lines 8353-8383 expose the video subsystem connection register. Fields select PPI broadcast modes and connectivity for `PPI0/1/2_TX`, `PVP0IN`, and `PIXC0IN`.
- `REG_SWU0_*` through `REG_SWU6_*` at lines 8385-8653 define seven System Watchpoint Unit instances. Each instance has global control/status plus four groups of control, lower/upper address, ID, count, bandwidth target, history, and current registers.
- Shared `SWU_*` bitfields at lines 8655-8776 define global enable/reset, match/interrupt/bandwidth status, watchpoint control actions and comparison enables, ID mask/value fields, count fields, target min/max bandwidth, history windows, and current bandwidth/count.
- `REG_SDU0_*` and shared `SDU_*` bitfields at lines 8778-8871 define the System Debug Unit ID/control/status, memory access controls, DMA read/write data registers, boot/debug message flags, and group halt master/slave selectors.
- `REG_EMAC0_*` and `REG_EMAC1_*` at lines 8873-9182 define two Ethernet MAC instances. Each instance exposes MAC configuration/filtering, SMI PHY management, flow control, VLAN, debug and interrupt registers, MAC address registers, MMC counters and masks, IP checksum offload counters, PTP timestamp/PPS registers, and DMA descriptor/status/control registers.
- Shared `EMAC_*` bitfields at lines 9183-10067 define MAC configuration, frame filter, SMI address/data, flow control, VLAN, debug state, top-level interrupt status/mask, MMC control and RX/TX interrupt/mask bits, IPC RX interrupt/mask bits, timestamp/PTP controls, PPS controls, DMA bus mode/status/opmode/interrupt enable/missed-frame/watchdog/SCB bus fields.
- `REG_SPORT0_*` through `REG_SPORT2_*` at lines 10069-10167 define three SPORT instances, each split into half SPORT `A` and `B`. Each half has control, divisor, multichannel control, channel-select, error/status, control 2, primary TX/RX buffer, and secondary TX/RX buffer registers.
- Shared `SPORT_*` bitfields at lines 10169-10552 define control/status for transfer direction, primary/secondary enable and FIFO status, frame sync and clock modes, I2S/serial multichannel operation, packing, word length, bit order, companding/right-justification, divisors, multichannel windows, error masks/status, current channel, and clock/frame-sync muxing. Half `B` fields reuse the common enumerations from half `A`.
- `REG_SPI0_*` and `REG_SPI1_*` at lines 10554-10600 define two SPI instances with control, RX/TX control, clock, delay, slave select, word counts/reloads, interrupt masks/set/clear, status/latched interrupt, and RFIFO/TFIFO registers.
- Shared `SPI_*` bitfields at lines 10602-10833 define `SPI_CTL`, `SPI_RXCTL`, `SPI_TXCTL`, `SPI_CLK`, `SPI_DLY`, and the beginning of `SPI_SLVSEL`. Visible SPI options include multiple-I/O mode, fast mode, flow-control configuration, bit order, word size, MISO enable, slave-select behavior, clock polarity/phase, open drain, protected slave select, master/slave mode, module enable, RX/TX FIFO watermarks, word counters, transfer initiation, baud, delay, and the first slave-select input value.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time substitution:

1. Code includes `defBF609.h`.
2. Peripheral code selects a `REG_*` address for a hardware register.
3. It composes register values with `BITM_*` masks, `BITP_*` shift positions, and `ENUM_*` field constants.
4. Separate MMIO access code performs the actual reads and writes.

The ordering mirrors the generated peripheral map: PWM tail, video, SWU, SDU, EMAC, SPORT, then SPI. Runtime sequencing rules such as enabling clocks, resetting DMA, clearing interrupts, polling busy bits, and ordering descriptor setup are not encoded here.

## State And Data Effects

The header slice owns no mutable software state and has no direct side effects. It names hardware state in BF609 peripherals:

- PWM output mode and duty-cycle state for four complementary channels.
- Video subsystem routing state among PPI, PVP, and PIXC endpoints.
- Watchpoint and bandwidth-monitoring state across seven SWU instances.
- Debug/emulation, halt, memory access, DMA, reset, and boot-message state in SDU0.
- Ethernet MAC state for two controllers, including frame filtering, PHY management, counters, interrupt masks/status, PTP timestamping, PPS output, DMA descriptors, DMA process states, and bus-master status.
- SPORT state for three serial-port instances and six half-ports, including clocking, frame sync, multichannel selection, buffers, and error reporting.
- SPI state for two controllers, including transfer format, FIFO thresholds, flow control, word counters, interrupt-visible FIFO request behavior, baud rate, delay, and slave-select state.

If these macros are used incorrectly, the state changes occur in hardware through consumers outside this chunk.

## Dependencies

- All `BITM_*` and `ENUM_*` values use `_ADI_MSK(..., uint32_t)`, so this chunk depends on earlier header definitions that provide `_ADI_MSK` and `uint32_t`.
- The register names depend on the BF609 memory map. Downstream low-level code must use the exact `REG_*` constants as MMIO addresses for the target chip.
- Adjacent chunks provide surrounding register families: earlier PWM registers before line 8172 and the rest of the SPI definitions after line 10833.
- Hardware-access helpers, volatile pointer casts, or assembly/C runtime code elsewhere are responsible for actual MMIO reads/writes. This header only supplies constants.
- Field names and enumerations are shared across repeated instances. For example, PWM B/C/D control registers reuse `ENUM_PWM_*`, SPORT half B fields reuse `ENUM_SPORT_*`, and EMAC0/EMAC1 and SPI0/SPI1 share common `EMAC_*` and `SPI_*` bitfield macros.

## Risks And Invariants

- This is generated hardware metadata. Manual edits are high risk because spelling and numeric values are the API; a typo can compile cleanly while directing code to the wrong MMIO address or bit.
- The chunk starts and ends inside larger logical register families. `PWM_ACTL` depends on preceding PWM context, and `SPI_SLVSEL` is incomplete at the chunk boundary.
- Repeated hardware instances are structurally similar but not interchangeable. `SWU0` uses a different base range than `SWU1`-`SWU5` and `SWU6`; `EMAC0` and `EMAC1` have distinct address windows; `SPORT0`-`SPORT2` and `SPI0`-`SPI1` have regular but instance-specific addresses.
- Mask and enumeration names sometimes encode active-low or inverse semantics. Examples include PWM `DISLO`/`DISHI`, EMAC frame-filter controls, interrupt masks, and SPI slave-select polarity. Consumers must not infer enable/disable semantics from macro value alone.
- Status and control fields are mixed in the same namespace. Some bits represent writable controls, some read-only status, some interrupt/status clear conditions, and some counters. This chunk does not document access type or write-one-to-clear behavior.
- Several comments contain spelling or wording quirks from generated metadata, such as `FLow`, `Auxilary`, `Deffered`, and `KeDiscard`; those should not be treated as authoritative prose cleanup targets without regenerating the header.

## Unresolved Cross-Chunk References

- Lines before 8172 contain earlier PWM register definitions, including timer and delay registers that lead into the channel-control and duty macros visible here.
- Lines after 10833 contain the rest of `SPI_SLVSEL` enumerations plus later SPI register fields such as word counts, interrupt masks/status, FIFO fields, or subsequent peripherals if present.
- The file-level include guard, generation provenance, base typedefs, and `_ADI_MSK` definition are outside this chunk.
- Actual BF609 peripheral programming sequences are outside this header. EMAC DMA descriptor layout, SPORT DMA usage, SPI interrupt handling, SWU watchpoint setup, and SDU debug access all require consumer code or hardware manuals not present in this chunk.
- Any merged per-file report should reconcile this chunk with neighboring chunks so shared macro families are not described as separate APIs when they are one generated register namespace.
