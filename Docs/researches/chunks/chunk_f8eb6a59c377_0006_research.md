# Chunk Research: chunk_f8eb6a59c377_0006

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`
Line range: 13776-16795

## Scope

This chunk is a generated-style C header region for ADSP-BF606/Blackfin hardware definitions. It contains no functions, structs, executable branches, or storage definitions. Its API surface is entirely preprocessor constants: register addresses, bit positions (`BITP_*`), typed bit masks (`BITM_*` using `_ADI_MSK`), enumerated field values (`ENUM_*`), older-name aliases, and peripheral-specific aliases onto generic DMA channel register names.

The chunk starts inside the USB `POWER` field definitions, covers most remaining USB register bitfield definitions, then moves through core-local data/instruction memory, interrupt controller, core timer, debug, trace, watchpoint, performance monitor, and DMA alias definitions. It ends in the middle of the `MDMA2_DST_*` alias family.

## APIs And Macro Families

### USB register fields

The first half of the chunk defines USB register fields and symbolic values:

- `USB_POWER` tail: suspend and suspend-output-enable masks/enums are continued from a prior chunk.
- Endpoint interrupt status and enable registers: `USB_INTRTX`, `USB_INTRRX`, `USB_INTRTXE`, and `USB_INTRRXE` expose endpoint bit positions and masks. Tx includes endpoint 0-11, while Rx definitions start at endpoint 1 and go through endpoint 11.
- Global USB interrupt status/enable registers: `USB_IRQ` and `USB_IEN` define VBUS error, session request, disconnect/connect, SOF, reset/babble, resume, and suspend flags with enable/disable or pending/not-pending enum values.
- Framing, endpoint selection, and test mode: `USB_FRAME`, `USB_INDEX`, and `USB_TESTMODE` expose frame number, selected endpoint index, force-host/device, FIFO access, packet, K-state, J-state, SE0_NAK, and TEST_SE0_NAK fields.
- Indexed endpoint fields with `USB_EPI_*` and `USB_EP0I_*` prefixes define endpoint max packet, Tx/Rx control/status, counts, endpoint types, NAK limit, and configuration data for the currently selected indexed endpoint.
- Direct endpoint fields with `USB_EP_*` and `USB_EP0_*` prefixes mirror many indexed endpoint definitions for endpoint register views: host/peripheral variants of endpoint 0 CSR, Tx/Rx CSR, max packet, counts, transfer type, NAK limit, and config data.
- FIFO and endpoint metadata: `USB_TXFIFOSZ`, `USB_RXFIFOSZ`, `USB_TXFIFOADDR`, `USB_RXFIFOADDR`, `USB_EPINFO`, `USB_RAMINFO`, and `USB_LINKINFO` provide FIFO sizing/address and capability masks.
- Device/session control: `USB_DEV_CTL` covers A/B-device, full/high-speed, low-speed, VBUS level, host mode/request, and session status.
- USB reset and multipoint host fields: `USB_SOFT_RST`, `USB_MP_TXFUNCADDR`, `USB_MP_TXHUBADDR`, `USB_MP_TXHUBPORT`, `USB_MP_RXFUNCADDR`, `USB_MP_RXHUBADDR`, and `USB_MP_RXHUBPORT`.
- USB DMA, Link Power Management, battery charging, PHY, and PLL/oscillator fields: `USB_DMA_IRQ`, `USB_DMA_CTL`, `USB_CT_UCH`, `USB_CT_HHSRTN`, `USB_CT_HSBT`, `USB_LPM_ATTR`, `USB_LPM_CTL`, `USB_LPM_IEN`, `USB_LPM_IRQ`, `USB_LPM_FADDR`, `USB_VBUS_CTL`, `USB_BAT_CHG`, `USB_PHY_CTL`, and `USB_PLL_OSC`.

The USB definitions use a consistent convention:

- `BITP_*` gives a shift/bit position.
- `BITM_*` gives the already-shifted mask.
- `ENUM_*` gives legal symbolic field encodings, usually already shifted into position.

Callers are expected to combine these constants with memory-mapped register access code defined elsewhere. This chunk does not define the USB register base addresses or accessors.

### Data memory unit

Lines 15531-15767 introduce `Data Memory Unit Registers`:

- Address macros for L1 data memory/CPLB registers: `SRAM_BASE_ADDRESS`, `DMEM_CONTROL`, `DCPLB_STATUS`, `DCPLB_FAULT_STATUS`, `DCPLB_FAULT_ADDR`, `DCPLB_ADDR0`-`DCPLB_ADDR15`, `DCPLB_DATA0`-`DCPLB_DATA15`, `DTEST_COMMAND`, `DTEST_DATA0`, `DTEST_DATA1`, `L1DBNKA_PELOC`, and `L1DBNKB_PELOC`.
- `DCPLB_FAULT_STATUS` is an older alias of `DCPLB_STATUS`.
- Field macros cover SRAM base address, data memory configuration/cache/CPLB enable controls, DCPLB status fault metadata, CPLB address/data descriptor fields, data-test command fields, and L1 data bank parity error locations.

Important state modeled by these constants includes whether L1 data memory is SRAM/cache, whether DCPLBs are enabled, cacheability/write-through/page-size attributes, supervisor/user read/write permissions, dirty/lock/valid bits, and parity-test controls.

### Instruction memory unit

Lines 15768-15954 introduce `Instruction Memory Unit Registers`:

- Address macros for instruction memory/CPLB registers: `IMEM_CONTROL`, `ICPLB_STATUS`, `CODE_FAULT_STATUS`, `ICPLB_FAULT_ADDR`, `CODE_FAULT_ADDR`, `ICPLB_ADDR0`-`ICPLB_ADDR15`, `ICPLB_DATA0`-`ICPLB_DATA15`, `ITEST_COMMAND`, `ITEST_DATA0`, `ITEST_DATA1`, `L1IBNKA_PELOC`, `L1IBNKB_PELOC`, and `L1IBNKC_PELOC`.
- `CODE_FAULT_STATUS` aliases `ICPLB_STATUS`; `CODE_FAULT_ADDR` aliases `ICPLB_FAULT_ADDR`.
- Field macros define instruction memory cache/CPLB enable, cache bypass, LRU priority reset, way locking, ICPLB fault metadata, ICPLB descriptor page/cache/priority/read/lock/valid bits, instruction-test command fields, and instruction-bank parity error locations.

### Core interrupt and timer/debug support

Lines 15955-16332 define core-local register addresses and fields:

- Interrupt controller (`ICU0`/`ICU`): event vector addresses `EVT0`-`EVT15`, `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`; masks cover IVG7-IVG15 plus timer, hardware error, global interrupt enable, exception, NMI, reset, emulator, priority watermark, and system interrupt ID fields.
- Core timer (`TMR0`/`TMR`): `TCNTL`, `TPERIOD`, `TSCALE`, `TCOUNT`; masks cover interrupt sticky status, auto reload, enable, low-power mode, and scale value.
- Debug unit (`DBG0`/`DBG`): `DSPID` fields for company, major architecture, and core ID; includes an enum naming BF533-compatible major architecture.
- Trace unit (`TB0`/`TB`): `TBUFCTL`, `TBUFSTAT`, and `TBUF`; masks cover trace compression, overflow, enable, power, and trace-buffer count.
- Watchpoint unit (`WP0`/`WP`): instruction and data watchpoint control/address/count/status registers (`WPIACTL`, `WPIA0`-`WPIA5`, `WPIACNT0`-`WPIACNT5`, `WPDACTL`, `WPDA0`-`WPDA1`, `WPDACNT0`-`WPDACNT1`, `WPSTAT`) and their field masks.
- Performance monitor (`PF0`/`PF`): `PFCTL`, `PFCNTR0`, and `PFCNTR1`; field masks select monitored events, cycle/edge counting, enable fields, emulator/exception events, and power.

### DMA alias definitions

Starting at line 16334, this chunk maps peripheral-specific DMA names onto generic DMA channel register macros:

- SPORT aliases: `SPORT0_A_DMA_*` to `REG_DMA0_*`, `SPORT0_B_DMA_*` to `REG_DMA1_*`, `SPORT1_A_DMA_*` to `REG_DMA2_*`, `SPORT1_B_DMA_*` to `REG_DMA3_*`, `SPORT2_A_DMA_*` to `REG_DMA4_*`, and `SPORT2_B_DMA_*` to `REG_DMA5_*`.
- SPI aliases: `SPI0_TXDMA_*`/`SPI0_RXDMA_*` map to `REG_DMA6_*`/`REG_DMA7_*`; `SPI1_TXDMA_*`/`SPI1_RXDMA_*` map to `REG_DMA8_*`/`REG_DMA9_*`.
- Other peripheral aliases: `RSI0_DMA_*` maps to `REG_DMA10_*`, `SDU0_DMA_*` maps to `REG_DMA11_*`, `LP0_DMA_*` through `LP3_DMA_*` map to `REG_DMA13_*` through `REG_DMA16_*`.
- UART aliases: `UART0_TXDMA_*`/`UART0_RXDMA_*` map to `REG_DMA17_*`/`REG_DMA18_*`; `UART1_TXDMA_*`/`UART1_RXDMA_*` map to `REG_DMA19_*`/`REG_DMA20_*`.
- Memory DMA aliases: `MDMA0_SRC_*`, `MDMA0_DST_*`, `MDMA1_SRC_*`, `MDMA1_DST_*`, and `MDMA2_SRC_*` map to `REG_DMA21_*` through `REG_DMA25_*`.
- The chunk ends after `MDMA2_DST_DSCPTR_PRV`, so the remainder of `MDMA2_DST_*` aliases must be in the next chunk.

Each complete DMA alias family usually contains descriptor pointer, start/current address, config, X/Y count and modify registers, current descriptor/state registers, and bandwidth limit/monitor count registers. The aliases are pure naming conveniences; the underlying address definitions are the `REG_DMA*_*` macros defined elsewhere.

## Control Flow

There is no runtime control flow. The only ordering dependency is preprocessor availability:

- `_ADI_MSK` must be defined before the `BITM_*` and `ENUM_*` macros are expanded.
- Underlying register-address names such as `REG_DMA0_DSCPTR_NXT` must exist before peripheral DMA aliases are used.
- Consumers choose control flow externally by reading/writing the hardware registers these macros name.

## State Modeled

This chunk models hardware state through symbolic constants:

- USB state: endpoint interrupt latches/enables, global USB interrupt latches/enables, host/peripheral endpoint CSR bits, FIFO layout, endpoint type/protocol, DMA channel control, LPM status/interrupts, VBUS/battery charging, PHY, and oscillator/PLL controls.
- Memory-management state: L1 data/instruction cache/SRAM mode, CPLB enablement, CPLB fault metadata, CPLB descriptor permissions/cacheability/page size, lock/valid/dirty attributes, and parity/test state.
- Core state: interrupt vectors/masks/latches/pending status, timer count/control, debug core ID, trace-buffer state, watchpoint configuration/status, and performance monitor configuration/counters.
- DMA mapping state: logical peripheral DMA channels are bound by aliases to generic DMA channel register sets.

The header does not allocate or mutate state; actual state lives in BF606 memory-mapped hardware registers.

## Dependencies

- `_ADI_MSK(mask, type)` is required for all typed masks/enums. It is defined outside this chunk near the top of the same header.
- Standard integer type names used in `_ADI_MSK` invocations (`uint8_t`, `uint16_t`, `uint32_t`) must be available according to the compilation path that includes this header.
- USB register address/base definitions are outside this chunk; this chunk only provides many USB field constants.
- Generic DMA channel register macros (`REG_DMA0_*` through at least `REG_DMA26_*`) are outside this chunk and are required by the DMA aliases.
- The constants assume the BF606 memory map and bit assignments. They are hardware ABI, not portable software logic.

## Risks

- Because these are preprocessor macros, there is no type safety beyond whatever `_ADI_MSK` provides. Incorrect composition of masks, unshifted values, or enum constants can silently generate invalid register writes.
- The chunk starts and ends mid-family. A partial report or partial include extraction would be incomplete for `USB_POWER` and `MDMA2_DST_*`.
- Several aliases intentionally share addresses (`DCPLB_FAULT_STATUS`/`DCPLB_STATUS`, `CODE_FAULT_STATUS`/`ICPLB_STATUS`, `CODE_FAULT_ADDR`/`ICPLB_FAULT_ADDR`). Tools that require one unique symbolic name per address must treat these as aliases rather than duplicate-register errors.
- USB host/peripheral and indexed/direct endpoint CSR families contain similarly named fields with different prefixes and sometimes different semantics. Mechanical search/replace across `USB_EPI_*`, `USB_EP_*`, `USB_EP0I_*`, and `USB_EP0_*` can target the wrong register view.
- DMA aliases depend on a fixed channel-to-peripheral mapping. If silicon revisions or board support code use different DMA routing, these aliases may be misleading.
- The line range includes hardware-control bits for cache/CPLB, interrupt masks, trace/watchpoints, USB PHY, and DMA. Bad writes by downstream code can affect memory protection, interrupt delivery, debug state, or bus transfers.

## Unresolved Cross-Chunk References

- The beginning of the `USB_POWER` block is in the previous chunk; this chunk only includes the final suspend-related definitions from that register.
- USB register address macros and earlier USB field families are outside this chunk.
- `_ADI_MSK` and any include guards or C/C++ compatibility wrappers are outside this chunk.
- `REG_DMA*_*` generic channel register definitions are earlier in the file and not included in this chunk.
- The `MDMA2_DST_*` alias group is cut off at `MDMA2_DST_DSCPTR_PRV`; the remaining aliases, if present, are in the next chunk.
- Any final header footer, trailing aliases, or additional peripheral mappings after line 16795 are outside this chunk.
