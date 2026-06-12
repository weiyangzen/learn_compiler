# Chunk Research: chunk_3babe255c56b_0007

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF609.h`
Line range: 16643-19426

## Scope

This chunk is the final slice of the generated ADSP-BF609 register definition header. It contains C preprocessor constants only: register addresses, bit positions, typed bit masks, enumerated field values, alias macros, numeric channel/interrupt/trigger IDs, hardware parameter constants, memory-map constants, and the closing include-guard `#endif`.

No functions, structs, executable statements, or runtime storage are defined here. The macro API is consumed by low-level Blackfin startup, board, driver, interrupt, DMA, and MMU/cache code that needs symbolic names for memory-mapped registers and packed hardware fields.

## APIs And Data Defined

The chunk starts in the USB register field area:

- `USB_EP_TXTYPE`, `USB_EP_RXTYPE`, and `USB_EP0_NAKLIMIT` define endpoint target, transfer speed, protocol, and endpoint-0 timeout fields.
- `USB_EP0_CFGDATA` exposes feature capability bits for aggregate/split packets, endian mode, high-bandwidth modes, dynamic FIFO sizing, soft connect, and UTMI width.
- `USB_DMA_IRQ` and `USB_DMA_CTL` define eight USB DMA pending bits plus DMA burst mode, error, endpoint assignment, interrupt enable, mode, direction, and enable fields.
- `USB_CT_*`, `USB_LPM_*`, `USB_VBUS_CTL`, `USB_BAT_CHG`, `USB_PHY_CTL`, and `USB_PLL_OSC` cover USB chirp/timeout constants, Link Power Management state/control/interrupts, VBUS drive, battery-charger detection, PHY power/hibernate, and PLL oscillator fields.

The core memory-management and debug MMR sections define both addresses and field layouts:

- Data Memory Unit macros for `SRAM_BASE_ADDRESS`, `DMEM_CONTROL`, `DCPLB_STATUS`, `DCPLB_FAULT_ADDR`, `DCPLB_ADDR0..15`, `DCPLB_DATA0..15`, `DTEST_COMMAND`, `DTEST_DATA0..1`, and L1 data-bank parity-location registers. Associated fields describe SRAM base matching, L1 data cache configuration, DCPLB enable/status/fault data, CPLB page size/cacheability/access/lock/valid flags, test-command selection, and parity error location.
- Instruction Memory Unit macros for `IMEM_CONTROL`, `ICPLB_STATUS`, `ICPLB_FAULT_ADDR`, `ICPLB_ADDR0..15`, `ICPLB_DATA0..15`, `ITEST_COMMAND`, `ITEST_DATA0..1`, and L1 instruction-bank parity-location registers. Associated fields mirror the instruction-side CPLB, cache, test, and parity controls.
- Core Event Controller macros for `EVT0..15`, `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`, with bitfields for event vectors, interrupt masks/pending/latches, priority, and system interrupt ID.
- Core timer macros for `TCNTL`, `TPERIOD`, `TSCALE`, and `TCOUNT`, with timer enable, auto-reload, wakeup, and interrupt related fields.
- Core debug and observation macros for `DSPID`, `TBUFCTL`, `TBUFSTAT`, `TBUF`, watchpoint instruction/data address registers and counters, `WPSTAT`, `PFCTL`, and `PFCNTR0..1`.

The DMA alias section maps peripheral-facing names to generic DMA register banks. Each alias family exposes the standard descriptor, address, config, X/Y count/modifier, current/prior descriptor, status, and bandwidth limit/monitor registers:

- SPORT channels map to `REG_DMA0..5`.
- SPI TX/RX channels map to `REG_DMA6..9`.
- RSI and SDU map to `REG_DMA10..11`.
- LP0..3 map to `REG_DMA13..16`, with DMA channel 12 reserved.
- UART TX/RX channels map to `REG_DMA17..20`.
- MDMA source/destination streams map to `REG_DMA21..28`.
- EPPI channels map to `REG_DMA29..34`.
- PIXC channels map to `REG_DMA35..37`.
- PVP camera/memory pipe channels map to `REG_DMA38..46`.

The final numeric ID tables define:

- DMA error channel IDs `CHID_*` for channel numbers 0-46, preserving reserved slot 12.
- System interrupt IDs `INTR_*` for 0-139, including core faults, timers, PINT, CNT, PWM, TWI, software interrupts, ACM, CAN, SPORT, SPI, RSI, SDU, EMAC, LP, UART, MDMA/CRC, EPPI, PIXC, PVP, USB, TRU, DMAC, CGU, DPM, and SWU sources.
- `PARAM_*` hardware facts for module instance sizes and capabilities: system/core counts, RSI, link ports, timers, GPIO widths, SMC, EPPI data widths, PWM features, video subsystem presence, SDU identity, EMAC queue counts, SPI capabilities, ACM, DDR, SCB, SEC, TRU, RCU, SPU, CGU defaults, DPM, USB, and L1DM base metadata.
- Trigger Routing Unit master IDs `TRGM_*` and slave IDs `TRGS_*`, including timers, PINT blocks, CNT/PWM/ACM, DMA-capable peripherals, MDMA, EPPI/PIXC/PVP, USB data, SEC fault, software triggers, SWU events, TRU IRQs, NMI/wakeup inputs, and reserved numeric holes.
- Memory map macros for internal/external address ranges, DDR, async memory banks, L2 ROM/SRAM, per-core L1 data/instruction/scratchpad ranges, system MMR range, and core MMR ranges.

## Control Flow

There is no direct control flow in this chunk. All behavior is indirect through macro expansion in consumers.

Typical consuming flows are:

1. Code includes `defBF609.h`.
2. Register-address macros are used as MMIO addresses or as assembler constants.
3. `BITP_*`, `BITM_*`, and `ENUM_*` macros are used to pack, test, clear, or decode hardware register fields.
4. `CHID_*`, `INTR_*`, `TRGM_*`, and `TRGS_*` numeric IDs are passed to DMA error handling, SEC interrupt configuration, and TRU routing code.
5. `MEM_*` and `PARAM_*` constants guide memory setup, cache/CPLB tables, linker/startup assumptions, and device-capability conditionals.

The USB and CPLB/cache macros are especially control-sensitive: a consumer can enable DMA, enable or disable caches/CPLBs, route interrupts/triggers, or transition USB PHY/LPM state by writing values composed from these constants.

## State And Data Effects

The header itself has no mutable state. The constants describe mutable hardware state:

- USB endpoint, DMA, PHY, LPM, VBUS, charger-detect, and PLL registers.
- Core data and instruction memory controls, CPLB descriptors, fault-status registers, cache/test arrays, and parity reporting.
- Core interrupt/event controller state, core timer state, trace buffer state, watchpoint configuration/status, and performance monitor counters.
- Peripheral DMA channels and their descriptors/current transfer state through alias macros.
- Interrupt controller, DMA controller, and TRU routing numeric identities.
- Physical memory regions and per-core local memory layout.

Because these macros name privileged hardware resources, an incorrect use in consumers can alter processor execution, memory protection, cacheability, interrupt routing, DMA ownership, or device power/link state.

## Dependencies

- All bit-mask macros depend on `_ADI_MSK(mask, type)`, defined near the start of this same file. In C mode it casts masks to `uint8_t`, `uint16_t`, or `uint32_t`; in assembler mode it leaves literal masks uncast.
- The typed masks depend on fixed-width integer typedefs being visible to C consumers before or through the toolchain context that includes this generated header.
- The address macros assume ADSP-BF609 MMR and memory layout. Core MMR addresses in this chunk use the `0xFFE...` range, while the final memory map describes system MMRs at `0xFFC00000..0xFFDFFFFF` and core MMRs at `0xFFE00000..0xFFFFFFFF`.
- DMA aliases depend on generic `REG_DMA0_*` through `REG_DMA46_*` macros defined earlier in `defBF609.h`. This chunk does not define those target `REG_DMA*` addresses.
- Interrupt, trigger, and parameter IDs depend on matching hardware-controller register definitions and drivers elsewhere in the file/tree. The numeric values are part of the hardware ABI and must align with SEC/TRU/DMAC programming models.
- The file-level include guard `_DEF_BF609_H` is opened before this range and closed by the final line in this chunk.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong bit position, mask, address, channel ID, interrupt ID, trigger ID, or memory boundary can silently program the wrong hardware resource.
- Macro names are an API. Existing C and assembly code may include these generated names directly, so renaming a macro can break builds even if the value is unchanged.
- Many macros are repeated by numbered instance: `DCPLB_ADDR0..15`, `ICPLB_DATA0..15`, `EVT0..15`, `WPIA0..5`, DMA aliases, `CHID_*`, `INTR_*`, and `TRG*_*`. Instance ordering must stay aligned with the hardware channel/vector table.
- Reserved slots are meaningful. DMA channel 12, interrupt IDs 65-67/69/71/130/132, and trigger IDs such as 0/32/70/79 preserve numeric alignment; consumers must not compact these tables.
- Some aliases intentionally preserve older names, such as `DCPLB_FAULT_STATUS` for `DCPLB_STATUS` and `CODE_FAULT_STATUS`/`CODE_FAULT_ADDR` for instruction CPLB fault registers. Removing them risks breaking legacy code.
- Core 0 and core 1 MMR ranges both appear as `0xFFE00000..0xFFFFFFFF` in the memory-map macros, reflecting per-core local address views rather than globally distinct physical ranges. Consumers must interpret those constants in core-local context.
- The chunk is generated vendor data. Manual edits risk divergence from Analog Devices hardware definitions and from other generated BF609 headers.

## Unresolved Cross-Chunk References

- The line range starts at the `USB_EP_TXTYPE` comment/body, but the preceding comment opener and earlier USB register definitions are outside this chunk.
- Earlier chunks define `_ADI_MSK`, module presence macros such as `__ADI_HAS_USB__`, the many `REG_*` MMR address macros referenced by the DMA aliases, and most peripheral-specific bitfield definitions.
- The DMA alias table refers to `REG_DMA0_*` through `REG_DMA46_*`, all defined before this range.
- The USB bitfields in this chunk refer to USB register address macros and earlier USB endpoint/control fields defined before line 16643.
- The final `#endif` closes an include guard opened near the top of the file; this chunk alone cannot show the full guard structure.
- Runtime users of the constants are outside this header. This chunk identifies the exposed hardware contract but not which board/startup/driver paths actually write each register.
