# Chunk Research: chunk_f8bd4976431d_0006

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`  
Line range: 13776-16795

## Scope

This chunk is a declarative hardware-definition slice of the BF607 register header. It contains no executable functions or C control statements. Its public API is a large set of preprocessor constants used by low-level firmware, board support code, interrupt handlers, and device drivers to address memory-mapped registers and compose register values.

The range starts in the USB register bitfield definitions, covers BF60x core/L1/debug/watchpoint/performance monitor register addresses and masks, and ends partway through the DMA alias table, specifically through `MDMA2_DST_DSCPTR_PRV`.

## APIs and Definitions

### USB bitfield API

Lines 13776-15529 define USB controller masks, positions, and enumerated values. The API naming pattern is consistent:

- `BITP_USB_*` gives the bit position or field shift.
- `BITM_USB_*` gives a typed mask via `_ADI_MSK(value,type)`.
- `ENUM_USB_*` gives ready-to-OR symbolic field values.

The visible USB groups include:

- Endpoint interrupt status and enable masks for transmit and receive endpoints: `USB_INTRTX`, `USB_INTRRX`, `USB_INTRTXE`, and `USB_INTRRXE` at lines 13782-13888. The transmit side includes endpoint 0 through 11, while receive-side macros in this range cover endpoint 1 through 11.
- Common USB interrupt status and enable fields: `USB_IRQ` and `USB_IEN` at lines 13890-13976 for VBUS errors, session requests, disconnect/connect, SOF, reset/babble, resume, and suspend.
- Frame and endpoint selector fields: `USB_FRAME` and `USB_INDEX` at lines 13978-13988.
- USB test modes at lines 13990-14002, including FIFO access and USB electrical test patterns.
- Indexed endpoint register fields: `USB_EPI_TXMAXP`, `USB_EPI_TXCSR_P`, `USB_EPI_TXCSR_H`, `USB_EP0I_CSR_P`, `USB_EP0I_CSR_H`, `USB_EPI_RXMAXP`, `USB_EPI_RXCSR_H`, `USB_EPI_RXCSR_P`, counts, types, NAK limits, and configuration data at lines 14004-14574.
- Global USB device and FIFO layout fields: `USB_DEV_CTL`, `USB_TXFIFOSZ`, `USB_RXFIFOSZ`, `USB_TXFIFOADDR`, `USB_RXFIFOADDR`, `USB_EPINFO`, `USB_RAMINFO`, `USB_LINKINFO`, and `USB_SOFT_RST` at lines 14576-14709.
- Multipoint host addressing fields for transmit and receive function/hub/port selection at lines 14711-14749.
- Non-indexed endpoint register fields mirroring the indexed forms: `USB_EP_TXMAXP`, `USB_EP0_CSR_H`, `USB_EP_TXCSR_H`, `USB_EP0_CSR_P`, `USB_EP_TXCSR_P`, `USB_EP_RXMAXP`, `USB_EP_RXCSR_H`, `USB_EP_RXCSR_P`, `USB_EP0_CNT`, `USB_EP_RXCNT`, `USB_EP0_TYPE`, `USB_EP_TXTYPE`, `USB_EP0_NAKLIMIT`, `USB_EP_RXTYPE`, and `USB_EP0_CFGDATA` at lines 14751-15321.
- USB DMA channel interrupt and control fields at lines 15323-15396. `USB_DMA_CTL` encodes burst mode, bus error status, endpoint assignment, interrupt enable, DMA mode, transfer direction, and channel enable.
- USB timing, Link Power Management, VBUS, charger-detection, PHY, and PLL/oscillator fields at lines 15398-15529.

These USB constants are intended for register read/modify/write code. There are several write-one/action-oriented fields visible in the comments, such as FIFO flush, data-toggle clear, service setup-end, and DMA enable/start. Call sites need hardware-sequence awareness; the macros themselves only encode bit values.

### Data memory unit API

Lines 15531-15766 define L1 data-memory register addresses and fields:

- Register addresses include `SRAM_BASE_ADDRESS`, `DMEM_CONTROL`, `DCPLB_STATUS`, `DCPLB_FAULT_STATUS`, `DCPLB_FAULT_ADDR`, `DCPLB_ADDR0` through `DCPLB_ADDR15`, `DCPLB_DATA0` through `DCPLB_DATA15`, `DTEST_COMMAND`, `DTEST_DATA0`, `DTEST_DATA1`, `L1DBNKA_PELOC`, and `L1DBNKB_PELOC`.
- `DCPLB_STATUS` and `DCPLB_FAULT_STATUS` intentionally alias the same address at lines 15540-15542.
- `DMEM_CONTROL` fields control parity, DAG port preferences, read parity checking, cache bypass, bank select, data memory configuration, and DCPLB enable.
- `DCPLB_DATA` enumerates page sizes from 1 KB through 64 MB, write-through/write-back, L2/L1 cacheability, dirty state, SRAM indication, supervisor/user write/read permissions, lock, and valid status.
- `DTEST_COMMAND` exposes fields for parity control/select, way selection, instruction/data access, bank/subbank selection, set index, double-word index, and command value.
- L1 data-bank parity error location fields expose bank-specific error address/bit location masks.

### Instruction memory unit API

Lines 15768-15953 mirror the data-memory structure for instruction memory:

- Register addresses include `IMEM_CONTROL`, `ICPLB_STATUS`, `ICPLB_FAULT_STATUS`, `ICPLB_FAULT_ADDR`, `ICPLB_ADDR0` through `ICPLB_ADDR15`, `ICPLB_DATA0` through `ICPLB_DATA15`, `ITEST_COMMAND`, `ITEST_DATA0`, `ITEST_DATA1`, `L1IBNKA_PELOC`, `L1IBNKB_PELOC`, and `L1IBNKC_PELOC`.
- `ICPLB_STATUS` and `ICPLB_FAULT_STATUS` share an address.
- `IMEM_CONTROL` fields control parity, cache bypass, instruction memory configuration, and ICPLB enable.
- `ICPLB_DATA` fields define page size, cacheability, CPLB user/supervisor permissions, lock, and validity for instruction fetch mappings.
- `ITEST_COMMAND` and instruction-bank parity location registers expose cache/test and parity diagnostics.

### Interrupt controller, core timer, debug, trace, watchpoint, and performance monitor API

Lines 15955-16357 provide core-visible register addresses and masks:

- Interrupt controller `ICU0` addresses: `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`. The masks define IVG7-IVG15 bits plus timer, hardware error, global interrupt enable, exception, NMI, reset, and emulator state bits. `IPRIO` exposes a priority watermark and `CEC_SID` exposes an 8-bit system interrupt ID.
- Core timer `TMR0` addresses: `TCNTL`, `TPERIOD`, `TSCALE`, and `TCOUNT`. `TCNTL` exposes sticky interrupt status, auto-reload, enable, and low-power mode bits; `TSCALE` exposes an 8-bit scaling value.
- Debug `DBG0` address: `DSPID`, with company, major architecture, and core-id fields. The visible enum names the major value as BF533-compatible.
- Trace buffer `TB0` addresses: `TBUFCTL`, `TBUFSTAT`, and `TBUF`. Control fields cover compression, overflow, enable, and power; status exposes a trace-buffer count.
- Watchpoint `WP0` addresses: instruction watchpoint control/address/counter registers for `WPIA0` through `WPIA5`, data watchpoint control/address/counter registers for `WPDA0` and `WPDA1`, and `WPSTAT`. Masks control instruction range pairs, inversion, counters, trigger actions, power, data access/source selection, and match status bits.
- Performance monitor `PF0` addresses: `PFCTL`, `PFCNTR0`, and `PFCNTR1`. Masks select events for monitor 0/1, enable each monitor, select emulator/exception event behavior, choose cycle/edge counting, and power the block.

### DMA alias API

Lines 16359-16795 start the peripheral-friendly DMA alias table. These macros do not introduce new addresses directly; they map semantic channel names onto generic `REG_DMA<n>_*` register macros defined elsewhere.

The visible aliases cover:

- `SPORT0_A_DMA` through `SPORT2_B_DMA` mapped to `REG_DMA0_*` through `REG_DMA5_*`.
- `SPI0_TXDMA`, `SPI0_RXDMA`, `SPI1_TXDMA`, and `SPI1_RXDMA` mapped to `REG_DMA6_*` through `REG_DMA9_*`.
- `RSI0_DMA` mapped to `REG_DMA10_*`.
- `SDU0_DMA` mapped to `REG_DMA11_*`.
- No alias for `REG_DMA12_*` is present in this visible slice; the sequence resumes with `LP0_DMA` on `REG_DMA13_*`.
- `LP0_DMA` through `LP3_DMA` mapped to `REG_DMA13_*` through `REG_DMA16_*`.
- `UART0_TXDMA`, `UART0_RXDMA`, `UART1_TXDMA`, and `UART1_RXDMA` mapped to `REG_DMA17_*` through `REG_DMA20_*`.
- `MDMA0_SRC`, `MDMA0_DST`, `MDMA1_SRC`, `MDMA1_DST`, `MDMA2_SRC`, and the beginning of `MDMA2_DST` mapped to `REG_DMA21_*` through `REG_DMA26_*`.

Each complete channel alias repeats the same register shape: `DSCPTR_NXT`, `ADDRSTART`, `CFG`, `XCNT`, `XMOD`, `YCNT`, `YMOD`, `DSCPTR_CUR`, `DSCPTR_PRV`, `ADDR_CUR`, `STAT`, `XCNT_CUR`, `YCNT_CUR`, `BWLCNT`, `BWLCNT_CUR`, `BWMCNT`, and `BWMCNT_CUR`. The chunk ends before the `MDMA2_DST` alias set is complete.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is imposed by hardware programming sequences in external code:

- USB drivers will combine masks/enums, select indexed endpoints via `USB_INDEX`, manipulate endpoint CSR bits, then respond to pending status bits from interrupt registers.
- Memory-management code will configure L1 data/instruction cache and CPLB entries by writing the address and data registers defined here.
- Interrupt code will inspect or modify `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`.
- Debug, trace, watchpoint, and performance-monitor users will power/enable blocks, configure match or event fields, and read status/counter registers.
- DMA users will use the semantic alias names to program the generic DMA channel registers without hard-coding channel numbers.

## State

The state represented by this chunk is entirely memory-mapped hardware state:

- USB endpoint state, FIFO sizing/addressing, interrupt pending/enabled state, DMA state, LPM state, PHY state, and VBUS/charger-detection state.
- L1 memory and CPLB configuration state, cacheability/protection descriptors, fault registers, and parity/test diagnostics.
- Core interrupt mask/pending/latch/priority state.
- Core timer control, period, scale, and count state.
- Debug identification, trace-buffer control/status/data, watchpoint configuration/status, and performance-counter state.
- Generic DMA channel state accessed through peripheral aliases.

The macros do not store state themselves; they are compile-time constants used to read and write volatile hardware locations.

## Dependencies

This chunk depends on definitions outside the range:

- `_ADI_MSK` must be defined earlier in the header or included support headers; every `BITM_*` and `ENUM_*` value uses it for typed masks.
- Fixed-width integer type names such as `uint8_t`, `uint16_t`, and `uint32_t` must be available.
- USB register address macros are outside this range; this chunk supplies many USB bitfield names but not the full USB address map.
- Generic DMA register macros `REG_DMA0_*` through at least `REG_DMA26_*` must be defined before the alias table can be used.
- Later interrupt-vector, trigger, channel-id, and parameter definitions likely bind these aliases to SIC/trigger metadata; this chunk only starts the DMA alias map.
- Consumers depend on hardware reference-manual semantics for side effects, clear-on-write behavior, sticky status, FIFO flushing, DMA start, CPLB validity, and protected register access.

## Risks and Edge Cases

- This header is generated-style hardware metadata. A one-bit error in a mask or position can silently break low-level firmware, and there is no local executable test surface in this chunk.
- Similar USB register groups exist in indexed and non-indexed forms, plus peripheral and host variants. The names are close enough that a driver can accidentally mix `USB_EPI_*` with `USB_EP_*`, or `_P` peripheral-mode fields with `_H` host-mode fields.
- Several USB bits are command or sticky-status bits rather than ordinary stored configuration. Using masks mechanically in read/modify/write code can accidentally clear, set, flush, stall, or start transfers if the hardware requires write-one semantics.
- `USB_DMA_CTL_EP` enumerates endpoints 0-15, while endpoint interrupt masks in this chunk only show endpoint bits through 11. This may be an intentional hardware split, but it is a cross-section mismatch that callers should not infer away.
- `DCPLB_STATUS`/`DCPLB_FAULT_STATUS` and `ICPLB_STATUS`/`ICPLB_FAULT_STATUS` are duplicate-address aliases. Any tooling that assumes unique macro-to-address mappings must account for intentional aliases.
- `REG_DMA12_*` has no visible semantic alias in this chunk. This may be reserved or defined in another chunk, but an automated channel map should not assume all numeric DMA channels are contiguous in alias form.
- The chunk ends in the middle of the `MDMA2_DST` alias set. A merged report must reconcile the remaining `MDMA2_DST` aliases and following DMA channels from the next chunk.

## Unresolved Cross-Chunk References

- The beginning of USB power-control definitions precedes line 13776; this chunk only contains the tail of `USB_POWER` fields.
- USB register address definitions and any top-level USB register block layout are outside this chunk.
- `_ADI_MSK`, integer typedef/includes, and global header guards are outside this chunk.
- Generic `REG_DMA<n>_*` definitions are outside this chunk, probably earlier in the file.
- The remainder of `MDMA2_DST` and any following DMA aliases, channel IDs, interrupt IDs, trigger IDs, and parameter macros occur after line 16795.
- Any whole-file synthesis should merge this chunk with adjacent chunks to verify endpoint count assumptions, DMA channel numbering, and whether reserved channel 12 is documented elsewhere.
