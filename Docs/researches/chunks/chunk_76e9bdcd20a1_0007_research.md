# Chunk Research: chunk_76e9bdcd20a1_0007

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF606.h`  
Line range: 16796-17724

## Scope

This chunk is the closing section of the ADSP-BF606 hardware definition header. It contains only C preprocessor constants: peripheral DMA register aliases, DMA error channel numbers, interrupt vector IDs, hardware feature parameters, trigger routing master/slave IDs, memory map ranges, and the final `_DEF_BF606_H` header guard terminator.

## APIs and Exports

The public surface is a set of `#define` macros intended for low-level firmware, runtime, board support, interrupt setup, DMA setup, linker/memory configuration, and device-driver code.

The first visible API group maps peripheral-specific DMA names to generic DMA register symbols. The chunk starts mid-family with `MDMA2_DST_ADDR_CUR` through `MDMA2_DST_BWMCNT_CUR`, all aliasing `REG_DMA26_*` symbols. It then defines full register-alias families for `MDMA3_SRC` on DMA channel 27, `MDMA3_DST` on channel 28, `EPPI0_CH0_DMA` on channel 29, `EPPI0_CH1_DMA` on channel 30, `EPPI2_CH0_DMA` on channel 31, `EPPI2_CH1_DMA` on channel 32, `EPPI1_CH0_DMA` on channel 33, and `EPPI1_CH1_DMA` on channel 34. Each family exposes descriptor, address, configuration, transfer count/modifier, current descriptor/address/status, and bandwidth counter registers via aliases such as `*_DSCPTR_NXT`, `*_ADDRSTART`, `*_CFG`, `*_XCNT`, `*_XMOD`, `*_YCNT`, `*_YMOD`, `*_STAT`, `*_BWLCNT`, and `*_BWMCNT`.

The DMA error channel ID API defines `CHID_*` numeric identifiers 0-34. These IDs cover SPORT0-2 A/B DMA channels, SPI0/1 TX/RX DMA, RSI0, SDU0, LP0-3, UART0/1 TX/RX, MDMA0-3 source/destination streams, and EPPI0/1/2 channel DMA. Slot 12 is explicitly reserved.

The interrupt API defines `INTR_*` vector numbers 0-139, with reserved gaps. It covers system and core events (`SEC0_ERR`, `CGU0_EVT`, watchdogs, L2 ECC, core double faults, hardware errors, NMI/parity errors), timers, pin interrupt blocks, counter/PWM/TWI/software interrupts, ACM/CAN, SPORT/SPI/RSI/SDU/EMAC/LP/UART, MDMA/CRC, EPPI, USB, TRU, DMAC, DPM, and SWU events.

The parameter API defines `PARAM_*` constants describing hardware instance capabilities and defaults. Visible groups include system counts, RSI width and interrupt count, link-port widths, timer count, GPIO port widths, static memory controller dimensions, EPPI widths, PWM feature flags, video-subsystem absence flags, SDU ID fields, Ethernet MAC queue counts, SPI capabilities/revisions, ACM trigger/address counts, DDR geometry, SCB master/slot counts, SEC/TRU/RCU/SPU counts, CGU default dividers, DPM counts, USB endpoint/FIFO/PHY settings, and one L1 data memory base parameter.

The trigger routing API defines `TRGM_*` trigger master IDs and `TRGS_*` trigger slave IDs. Master IDs include CGU, TIMER0, PINT, CNT, PWM, ACM, SPORT/SPI/RSI/SDU DMA, EMAC status, LP DMA, UART DMA, MDMA streams, EPPI DMA, USB data, SEC fault, software triggers, and SWU events. Slave IDs include reset outputs, TIMER0, core NMI inputs, TRU IRQs, the same DMA-capable peripherals, ACM trigger inputs, SDU slave trigger, core wake inputs, and SWU events.

The memory map API defines `MEM_*` ranges and sizes. It identifies two cores, the internal/external address split, shared DDR/LPDDR, shared async memory banks, shared L2 ROM/SRAM, per-core L1 data banks, per-core L1 instruction memory, per-core scratchpad SRAM, shared system MMRs, and per-core core MMRs.

## Control Flow

There is no runtime control flow in this chunk. The only flow is preprocessor substitution:

- Register aliases expand peripheral-specific names into generic `REG_DMA*` macro names defined elsewhere in the same header or included headers.
- Numeric ID macros are consumed by runtime code to select DMA error channels, interrupt vectors, trigger routing endpoints, and hardware parameter limits.
- Memory range macros are compile-time constants for startup code, linker scripts, cache/MMU setup, and address classification helpers.
- The final `#endif` closes the `_DEF_BF606_H` include guard opened earlier in the file.

## State and Data Model

The state represented here is hardware state, not mutable software state. The macros describe fixed BF606 silicon topology:

- DMA register alias state: DMA channel numbers 26-34 are bound to MDMA2 destination, MDMA3 source/destination, and EPPI channel DMA register windows.
- DMA error channel state: `CHID_*` values identify channels reported by the DMA controller error logic.
- Interrupt state: `INTR_*` values encode system event controller input/vector numbers, including reserved holes that must remain unassigned.
- Trigger routing state: `TRGM_*` and `TRGS_*` values encode trigger routing unit master/slave endpoint IDs.
- Hardware capability state: `PARAM_*` values encode counts, widths, feature presence flags, reset defaults, and revision fields.
- Address-space state: `MEM_*` values encode physical address ranges and sizes for shared external memory, internal memory, L2, L1, and MMR regions.

Several numeric domains intentionally overlap by name but not by meaning. For example, MDMA source/destination streams appear in `CHID_*`, `INTR_*`, `TRGM_*`, and `TRGS_*` domains with different numeric ranges. Consumers must use the macro family appropriate to the register field they are programming.

## Dependencies

This chunk depends on earlier definitions of `REG_DMA26_*` through `REG_DMA34_*`. The visible `MDMA*` and `EPPI*_DMA_*` macros are aliases only; they are unusable if the underlying `REG_DMA*` register macros are absent or changed.

It depends on the file-level include guard `_DEF_BF606_H`, opened before this chunk and closed at line 17724.

The numeric constants depend on the ADSP-BF606 hardware reference contract. They are not derived by code in this header, so correctness relies on generated data or manual synchronization with the processor specification.

Downstream dependencies likely include Blackfin libgloss startup/runtime code, interrupt controller setup, DMA driver code, trigger routing configuration, linker scripts, board memory initialization, and any code that tests BF606 feature counts through `PARAM_*` macros.

## Risks and Edge Cases

The chunk begins in the middle of the `MDMA2_DST` alias family. Lines immediately before this chunk define `MDMA2_DST_DSCPTR_NXT` through `MDMA2_DST_DSCPTR_PRV`; a merged report must combine those earlier aliases with the visible tail to avoid treating `MDMA2_DST` as partially defined.

The register aliases are mechanically patterned. A single wrong channel number, such as mapping an EPPI channel to the wrong `REG_DMA*` family, would compile cleanly but direct firmware to the wrong DMA registers.

The numeric ID families contain reserved holes. Code that assumes dense ranges can incorrectly address reserved interrupt or trigger slots, especially around interrupt IDs 65-71, 107-121, 130, and 132, and trigger slots 0, 32, 57-68, 70, and 79.

`PARAM_L1DM0_L1_BASE_ADDRESS` is defined as decimal `1111111110`, unlike the surrounding address constants that use hexadecimal notation. This may be intentional generated metadata, but it is visually suspicious and should be validated against other chunks or upstream BF606 definitions before consumers treat it as a physical address.

The memory map defines both `MEM_C0_BASE_MMR_CORE` and `MEM_C1_BASE_MMR_CORE` as `0xFFE00000` through `0xFFFFFFFF`. This may reflect core-local aliased MMR address spaces rather than a global physical distinction; consumers that model a unified address map need to account for that aliasing.

Core 1 L1 memory ranges precede core 0 L1 memory ranges in this chunk. Code generation or documentation that assumes core 0 appears first may produce misleading summaries.

The chunk ends the header guard. Any later appended definitions would fall outside the include guard and would be structurally suspect.

## Unresolved Cross-Chunk References

The opening of the header, include guard, any base include dependencies, and the `REG_DMA*` register macro definitions are outside this chunk.

The complete MDMA2 source and destination alias families begin before line 16796. The visible chunk only contains the final MDMA2 destination aliases and cannot fully establish that DMA channel 26 is consistently mapped across all MDMA2 destination registers.

Earlier chunks likely define peripheral register base addresses, bit fields, and the broader interrupt/system event controller register layout that give semantic context to the `INTR_*`, `TRGM_*`, `TRGS_*`, and `PARAM_*` constants here.

Other BF60x/BF609/BF607 headers may provide sibling-device comparisons needed to determine whether reserved slots, USB endpoint counts, SCB counts, and the decimal L1 base parameter are intentional BF606-specific values or generated-header anomalies.
