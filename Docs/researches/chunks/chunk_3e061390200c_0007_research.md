# Chunk Research: chunk_3e061390200c_0007

Source path: `sources/newlib-cygwin/libgloss/bfin/include/defBF607.h`
Line range: 16796-17724

## Scope

This chunk is the final macro-definition region of the generated ADSP-BF607 hardware header. It begins in the middle of the memory-DMA alias table at `MDMA2_DST_ADDR_CUR`, continues through the remaining DMA-channel aliases, then defines DMA error channel IDs, system interrupt IDs, hardware parameter constants, trigger-routing master/slave IDs, memory map constants, and the closing `#endif` for `_DEF_BF607_H`.

The range is C preprocessor data only. It contains no functions, structs, enums, inline helpers, or executable statements. The visible API is 670 `#define` constants consumed by Blackfin board, startup, driver, and low-level runtime code that needs symbolic names for BF607 DMA channels, interrupt slots, trigger endpoints, peripheral capabilities, and memory regions.

## APIs And Data Defined

- DMA register aliases map user-facing channel names onto lower-level `REG_DMA<n>_*` register macros. This chunk completes `MDMA2_DST_*` aliases, then defines complete alias groups for `MDMA3_SRC`, `MDMA3_DST`, `EPPI0_CH0_DMA`, `EPPI0_CH1_DMA`, `EPPI2_CH0_DMA`, `EPPI2_CH1_DMA`, `EPPI1_CH0_DMA`, and `EPPI1_CH1_DMA`.
- Each DMA alias group exposes the same descriptor/address/config/count/status shape: `DSCPTR_NXT`, `ADDRSTART`, `CFG`, `XCNT`, `XMOD`, `YCNT`, `YMOD`, current/prior descriptors, current address, status, current X/Y counts, and bandwidth limit/monitor counters.
- `CHID_*` constants assign DMA-controller error channel numbers 0-34. Reserved channel 12 is intentionally left as a comment-only gap.
- `INTR_*` constants assign system event controller interrupt source IDs. The visible list covers core faults, timers, pin interrupts, PWM, TWI, software interrupts, ACM, CAN, SPORT, SPI, RSI, SDU, EMAC, link ports, UART, MDMA/CRC, EPPI, USB, TRU, DMAC, CGU, DPM, and SWU events. Reserved interrupt IDs are preserved as comments.
- `PARAM_*` constants describe generated hardware capabilities and defaults, including system core/MDMA/software interrupt counts, RSI/link-port widths, timer count, GPIO port widths, SMC bus widths, EPPI widths, PWM feature flags, absent video blocks, SDU IDs, EMAC RX/TX counts, SPI capabilities, ACM trigger/address counts, DDR geometry, SCB topology, SEC/TRU/RCU/SPU counts, CGU defaults, DPM counts, USB capabilities, and one L1 data-memory parameter.
- `TRGM_*` constants define trigger-routing master IDs; `TRGS_*` constants define trigger-routing slave IDs. Both preserve reserved numeric gaps and include DMA, timer, pin interrupt, EMAC, EPPI, software, wakeup, and SWU trigger endpoints.
- `MEM_*` constants define the BF607 memory map: two cores, external/internal ranges, DDR, async memory and banks, shared L2 ROM/SRAM, per-core L1 data/instruction/scratchpad regions, system MMR space, and core MMR space.
- Line 17724 closes the file's include guard.

## Control Flow

There is no local runtime control flow. These macros affect external control flow indirectly through compile-time symbol selection and constant folding.

Typical consuming flow:

1. Platform-selection headers such as `cdefBF607.h` or `sys/_adi_platform.h` include `defBF607.h` for BF607 targets.
2. Driver or startup code uses `*_DMA_*` aliases to program the correct `REG_DMA<n>_*` registers without hard-coding DMA channel numbers.
3. Interrupt setup code uses `INTR_*` constants to route or enable SEC interrupt sources.
4. DMA error handling code uses `CHID_*` constants to decode DMAC error channel IDs.
5. Trigger-routing code uses `TRGM_*` and `TRGS_*` IDs to connect trigger masters to trigger slaves through TRU registers defined earlier in the file.
6. Linker scripts, boot code, memory tests, or platform code may use `MEM_*` constants to reason about valid BF607 address ranges.

Because the chunk is macro-only, a bad value does not create control flow locally; it redirects later low-level MMIO, interrupt, trigger, or memory-range logic in consumers.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- DMA alias macros name hardware state outside this file. Consumers writing through these aliases can change DMA descriptors, start addresses, transfer geometry, status handling, and bandwidth counters for MDMA and EPPI DMA channels.
- `INTR_*`, `CHID_*`, `TRGM_*`, and `TRGS_*` constants are numeric contracts with BF607 interrupt, DMA error, and trigger hardware. They control which external hardware source or sink a consumer addresses.
- `PARAM_*` constants expose static SoC configuration data. They may be used for array sizing, bounds checks, feature detection, and default clock/power setup.
- `MEM_*` constants describe address-space state but do not allocate or reserve memory by themselves.

## Dependencies

- The DMA aliases depend on `REG_DMA26_*` through `REG_DMA34_*` register-address macros defined earlier in `defBF607.h`.
- Interrupt, trigger, and parameter constants depend on the BF607 hardware manual or generator database for their numeric assignments. This chunk alone does not provide field-level register semantics.
- `sources/newlib-cygwin/libgloss/bfin/include/cdefBF607.h` includes this file and provides C-level dereference macros around the raw register definitions.
- `sources/newlib-cygwin/libgloss/bfin/include/sys/_adi_platform.h` selects `defBF607.h` or `cdefBF607.h` for BF607 platform builds.
- Neighbor headers `defBF606.h`, `defBF608.h`, and `defBF609.h` contain closely related generated maps. BF606 appears to match this chunk closely, while BF608/BF609 have shifted line positions and larger visible maps; they are useful comparison points but not substitutes for the BF607 contract.
- The include guard and earlier register definitions begin before this chunk, so this line range is not a standalone header.

## Risks And Invariants

- Numeric IDs are ABI-like hardware contracts. Changing a `CHID_*`, `INTR_*`, `TRGM_*`, `TRGS_*`, or `MEM_*` value can silently target the wrong channel, interrupt source, trigger endpoint, or address range.
- DMA alias groups must stay aligned with the underlying `REG_DMA<n>_*` channels. In this chunk, `MDMA3_SRC` maps to DMA27, `MDMA3_DST` to DMA28, EPPI0 channels to DMA29-30, EPPI2 channels to DMA31-32, and EPPI1 channels to DMA33-34.
- The chunk starts mid-group. `MDMA2_DST_DSCPTR_NXT` through `MDMA2_DST_DSCPTR_PRV` are outside this range, while `MDMA2_DST_ADDR_CUR` and later fields are inside it. Chunk-local completeness checks must account for this split.
- Reserved numeric gaps are intentional and should not be compacted. Examples include CHID 12, interrupt IDs 65-67, 69, 71, 130, 132, trigger master IDs 0, 32, 70, and trigger slave IDs 10-11, 32, 70, 79.
- The interrupt list jumps from EPPI1 status at 106 to USB at 122; the missing range is not annotated line-by-line in this chunk and should be treated as reserved or externally defined by the hardware map.
- `PARAM_L1DM0_L1_BASE_ADDRESS` is a decimal-looking value `1111111110`, unlike the later hexadecimal `MEM_*` address constants. This may be generated data, but it is visually anomalous and should be verified against the upstream generator or BF607 reference before reuse as an address.
- Core 0 and Core 1 core-MMR ranges both use `0xFFE00000-0xFFFFFFFF`. That overlap may reflect per-core local addressing rather than shared physical uniqueness; consumers should not infer a single global non-overlapping map from these macros alone.
- The file closes at line 17724. Any edit above this line can affect the validity of the whole include guard, not just this final chunk.

## Unresolved Cross-Chunk References

- The beginning of the `MDMA2_DST_*` alias group is in the previous chunk.
- All `REG_DMA<n>_*` macro definitions referenced by the DMA aliases are earlier in `defBF607.h`.
- Register-level definitions for SEC, TRU, DMAC, CGU, RCU, SPU, DPM, USB, and memory-controller registers are outside this line range.
- Field masks, bit meanings, and register access idioms are not defined in this chunk.
- Consumers that rely on these constants are mostly outside this header, especially platform-selection headers, startup code, interrupt controllers, DMA code, trigger-routing code, linker/memory setup, and board support files.
