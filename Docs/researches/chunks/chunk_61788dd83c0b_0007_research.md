# Chunk Research: chunk_61788dd83c0b_0007

Source: `sources/newlib-cygwin/libgloss/bfin/include/defBF608.h`
Line range: 16643-19426

## Scope

This chunk is the final slice of the generated Analog Devices ADSP-BF608 raw definition header. It starts in the USB controller bitfield section, then defines core-local data/instruction memory unit registers, interrupt-controller registers, core timer/debug/trace/watchpoint/performance-monitor registers, DMA peripheral aliases, DMA error channel IDs, system interrupt IDs, hardware parameter constants, trigger master/slave IDs, and the BF608 memory map. It ends by closing the `_DEF_BF608_H` include guard.

The chunk starts mid-USB register family at `USB_EP_TXTYPE`; preceding USB register address definitions and earlier USB bitfields are outside this range. It ends at the physical end of `defBF608.h`, so unresolved references after this point are cross-file or earlier-chunk references.

## APIs and Data Surface

This file exposes no functions, structs, or runtime storage. Its public interface is C preprocessor constants used by low-level firmware, board support code, startup code, interrupt code, and companion headers such as `cdefBF608.h`.

The visible macro API uses several conventions:

- `BITP_*` constants define bit positions for fields in memory-mapped registers.
- `BITM_*` constants define masks, normally wrapped in `_ADI_MSK(mask, type)` with an intended access width such as `uint8_t`, `uint16_t`, or `uint32_t`.
- `ENUM_*` constants define named field values that are already shifted into their register field position.
- Plain register-name constants such as `DMEM_CONTROL`, `EVT0`, `TCNTL`, and `PFCTL` define core MMR addresses.
- DMA alias macros such as `SPORT0_A_DMA_CFG` and `PVP0_CPDOA_DMA_STAT` map peripheral-facing names to generic `REG_DMA<n>_*` channel register names.
- `CHID_*`, `INTR_*`, `TRGM_*`, and `TRGS_*` macros publish numeric IDs for DMA error channels, system interrupts, trigger masters, and trigger slaves.
- `PARAM_*` macros expose generated device capability parameters.
- `MEM_*` macros describe BF608 memory ranges and sizes.

Major exported groups in this slice:

- USB endpoint/type, DMA, LPM, VBUS, battery-charger, PHY, and PLL/oscillator masks: `USB_EP_TXTYPE`, `USB_EP_RXTYPE`, `USB_EP0_CFGDATA`, `USB_DMA_IRQ`, `USB_DMA_CTL`, `USB_LPM_*`, `USB_VBUS_CTL`, `USB_BAT_CHG`, `USB_PHY_CTL`, and `USB_PLL_OSC`.
- Data memory unit registers and masks: `SRAM_BASE_ADDRESS`, `DMEM_CONTROL`, `DCPLB_STATUS`, `DCPLB_FAULT_STATUS`, `DCPLB_FAULT_ADDR`, `DCPLB_ADDR0` through `DCPLB_ADDR15`, `DCPLB_DATA0` through `DCPLB_DATA15`, `DTEST_COMMAND`, `DTEST_DATA0/1`, and `L1DBNKA/B_PELOC`.
- Instruction memory unit registers and masks: `IMEM_CONTROL`, `ICPLB_STATUS`, `CODE_FAULT_STATUS`, `ICPLB_FAULT_ADDR`, `CODE_FAULT_ADDR`, `ICPLB_ADDR0` through `ICPLB_ADDR15`, `ICPLB_DATA0` through `ICPLB_DATA15`, `ITEST_COMMAND`, `ITEST_DATA0/1`, and `L1IBNKA/B/C_PELOC`.
- Core interrupt-controller MMRs: event-vector slots `EVT0` through `EVT15`, `IMASK`, `IPEND`, `ILAT`, `IPRIO`, and `CEC_SID`.
- Core timer/debug/trace/watchpoint/performance monitor MMRs: `TCNTL`, `TPERIOD`, `TSCALE`, `TCOUNT`, `DSPID`, `TBUFCTL`, `TBUFSTAT`, `TBUF`, `WPIACTL`, `WPIA*`, `WPIACNT*`, `WPDACTL`, `WPDA*`, `WPDACNT*`, `WPSTAT`, `PFCTL`, and `PFCNTR0/1`.
- DMA aliases for SPORT, SPI, RSI, SDU, link ports, UART, MDMA, EPPI, PIXC, and PVP channels, covering generic DMA channels 0 through 46 except the reserved gap at channel 12.
- Numeric interrupt definitions `INTR_SEC0_ERR` through `INTR_SWU6_EVT`, with reserved holes preserved as comments.
- Numeric trigger definitions `TRGM_*` and `TRGS_*`, plus memory map macros for internal/external, DDR, async banks, L2, per-core L1, system MMR, and per-core core-MMR ranges.

## Control Flow

There is no executable control flow. The only compile-time behavior is preprocessor substitution.

The implied consumer flow is:

1. Include `defBF608.h` directly, or include a companion header that depends on it.
2. Use raw address constants or pointer aliases from another header to access memory-mapped registers.
3. Compose register values with `BITM_*` masks, `BITP_*` shifts, and `ENUM_*` field values.
4. Route DMA, interrupts, and triggers by using the numeric `CHID_*`, `INTR_*`, `TRGM_*`, and `TRGS_*` IDs.
5. Use `PARAM_*` and `MEM_*` macros for compile-time sizing, capability checks, linker/startup configuration, or memory-region validation.

Although the header has no branches, many macros describe hardware state transitions controlled by later code: enabling cache/CPLB, changing USB DMA state, arming watchpoints, acknowledging interrupts, starting timers, and programming DMA channels.

## State and Hardware Meaning

The macros describe BF608 hardware-visible state, not C variables.

USB state in this chunk includes endpoint target/speed/protocol selection, endpoint 0 NAK timeout, endpoint configuration capabilities, USB DMA interrupt pending bits, USB DMA channel control fields, LPM attributes/control/interrupts/function address, VBUS drive control, charger-detection status/control, PHY hibernate/restore/enable, and PLL oscillator configuration.

Data-memory state includes:

- L1 data SRAM base address masking.
- Data cache and CPLB control through `DMEM_CONTROL`, including parity control/select, DAG port preference, read parity checking, cache bypass, cache bank select, data memory configuration, and DCPLB enable.
- DCPLB fault metadata through `DCPLB_STATUS` and `DCPLB_FAULT_ADDR`.
- DCPLB descriptor address/data arrays, with page size, write-through/write-back, L1/L2 cacheability, dirty state, L1 SRAM marker, user/supervisor read/write permissions, lock, and valid bits.
- Data cache/test access controls through `DTEST_COMMAND` and parity error location masks for L1 data banks A/B.

Instruction-memory state mirrors the data-memory model with instruction-specific controls: `IMEM_CONTROL` configures LRU priority reset, read parity checking, cache bypass, way locking, instruction SRAM/cache mode, and ICPLB enable. `ICPLB_STATUS`, `ICPLB_ADDR`, and `ICPLB_DATA` describe instruction CPLB faults and entries; `ITEST_COMMAND` and L1 instruction bank parity-location masks support test/parity diagnostics.

Core interrupt state includes event-vector register addresses, interrupt mask/pending/latch bits for IVG levels and unmaskable classes, `IPRIO` priority watermark, and `CEC_SID` system interrupt ID. The `INTR_*` table maps system interrupt controller inputs to numeric IDs up to `INTR_SWU6_EVT` at 139.

Timer/debug/trace/watchpoint/performance state includes timer control flags, timer period/scale/count addresses, DSP identification fields, trace buffer enable/power/overflow/compression and count fields, instruction/data watchpoint enable/range/invert/counter/action/status fields, and two performance counters controlled by `PFCTL`.

DMA alias state is structural. Each peripheral alias family maps the same register set (`DSCPTR_NXT`, `ADDRSTART`, `CFG`, `XCNT`, `XMOD`, `YCNT`, `YMOD`, `DSCPTR_CUR`, `DSCPTR_PRV`, `ADDR_CUR`, `STAT`, current counts, and bandwidth counters) onto a specific generic DMA channel. The related `CHID_*` definitions publish the same channel numbering for DMA error reporting.

Memory map state describes the BF608 as a two-core processor, with external memory from `0x00000000` to `0xBFFFFFFF`, internal memory from `0xC0000000` to `0xFFFFFFFF`, 256 MB DDR and async regions, 32 KB L2 ROM, 256 KB L2 SRAM, per-core L1 data/instruction/scratchpad regions, and system/core MMR windows.

## Dependencies

This chunk depends on earlier definitions in the same header:

- `_ADI_MSK` is defined near the top of `defBF608.h`; every `BITM_*` and `ENUM_*` macro in this chunk relies on it.
- Standard integer typedefs such as `uint8_t`, `uint16_t`, and `uint32_t` must be available according to the earlier header setup.
- Earlier USB address macros and earlier USB bitfield groups are outside this line range but are part of the same generated hardware definition surface.
- Generic DMA channel register macros `REG_DMA0_*` through `REG_DMA46_*` are referenced by the alias section but are not defined in this chunk.

Cross-file consumers include:

- `cdefBF608.h`, which casts raw address macros from this header into typed volatile pointer aliases.
- Startup, interrupt, exception, cache/CPLB, DMA, USB, and linker support code that uses these constants directly.
- Hardware documentation or generator metadata, which is required for write side effects, reset values, reserved fields, valid programming sequences, and status-clearing semantics.

## Risks and Gotchas

- The line range starts mid-USB section. `USB_EP_TXTYPE` is complete in this slice, but the surrounding USB register address map and preceding USB control/status masks are not visible here.
- Several address macros are intentional aliases: `DCPLB_FAULT_STATUS` equals `DCPLB_STATUS`, `CODE_FAULT_STATUS` equals `ICPLB_STATUS`, and `CODE_FAULT_ADDR` equals `ICPLB_FAULT_ADDR`. Tools that assume one macro per address may report false duplicates.
- `BITM_USB_LPM_CTL_EN` is defined as mask `0x0C` while `BITP_USB_LPM_CTL_EN` is 2, implying a two-bit enable field despite a singular name. Consumers must treat it as a field, not a single bit.
- `USB_LPM_IRQ` has comments missing on the `LPMST` position/mask lines, unlike adjacent LPM interrupt fields. The mask itself is still defined.
- DMA channel 12 is reserved in both alias and `CHID_*` numbering. Code that iterates contiguous aliases by macro name cannot assume a peripheral for every channel number.
- `PARAM_L1DM0_L1_BASE_ADDRESS` is a decimal-looking constant `1111111110`, unlike the hex `MEM_*` addresses. It may be generated metadata rather than a directly usable physical address; consumers should verify intended base/radix before using it for address arithmetic.
- The core MMR ranges for `MEM_C0_BASE_MMR_CORE` and `MEM_C1_BASE_MMR_CORE` are both `0xFFE00000` to `0xFFFFFFFF`. That likely reflects per-core local address views, but naive global-memory-map tools may treat them as overlapping physical regions.
- `MEM_SIZE_ASYNC_*` macros use `0x4000000` rather than zero-padded `0x04000000`; the value is correct for 64 MB but string-format-sensitive scripts may need normalization.
- Many fields imply sticky, write-one-to-clear, or hardware-side-effect behavior (`TCNTL_INT`, `USB_DMA_CTL_EN`, `USB_DMA_CTL_ERR`, `TBUFCTL_OVF`, `WPSTAT_*`, interrupt latch bits). This header only gives encodings; safe read/modify/write policy is external.
- Because `ENUM_*` values are already shifted into position, callers must not shift them again by the matching `BITP_*` value.

## Unresolved Cross-Chunk References

- Earlier chunks define the include guard, `_ADI_MSK`, integer-type inclusion policy, and the USB register/address definitions preceding `USB_EP_TXTYPE`.
- Earlier chunks define the generic `REG_DMA<n>_*` channel register macros used by every DMA alias from `SPORT0_A_DMA_*` through `PVP0_CPDOA_DMA_*`.
- Hardware reset values, reserved-bit requirements, cache/CPLB invalidation ordering, interrupt acknowledge rules, USB DMA programming sequences, and trigger-routing side effects are not encoded in this chunk.
- Adjacent USB sections before line 16643 must be merged with this chunk for a full USB0 register model.
- Companion `cdefBF608.h` pointer aliases and any board/startup/linker code must be checked to see which raw macros from this chunk are actually dereferenced or used for memory layout.
- There is no later chunk for `defBF608.h`; line 19426 closes the header.
