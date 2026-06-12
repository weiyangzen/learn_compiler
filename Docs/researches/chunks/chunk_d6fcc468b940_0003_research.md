# Chunk Research: chunk_d6fcc468b940_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`
Line range: 6049-7358

## Scope

This chunk is the final slice of the DCE 10.0 generated register-address header. It contains only preprocessor `#define` constants for AMD display/audio/transfer hardware register offsets and then closes the header include guard with `#endif /* DCE_10_0_D_H */` at line 7358.

The range starts at the display PLL register block (`mmPLL_REF_DIV`) and covers these main register families:

- BPHYC PLL and VGA PPLL aliases for three PLL instances.
- BPHYC UNIPHY control, PLL, synchronization, test, TMDS/DisplayPort, TPG, and debug aliases for seven UNIPHY instances.
- DMIF page pipe arbitration, urgency, stutter, DPM, watermark, repeater, and debug registers for seven pipes.
- Azalia/HD-audio root, endpoint, codec, stream, converter, pin, CRC, DTO, DMA, interrupt/status, and indexed register constants.
- Blender (`BLND`) registers for seven display pipes.
- Writeback/color-conversion (`WB`/`CNV`) registers.
- DCFE/DCFEV frontend clock/reset/debug and DMIFV power registers.
- Hot-plug-detect (`HPD`) interrupt/control/filter registers for six HPD blocks.
- DCO scratch, interrupt, memory-power, clock, debug, power-management, soft-reset, and stereo-sync registers.
- DC I2C, DDC, generic I2C, and EDID detection register offsets.
- XDMA global, master pipe, and slave/channel register offsets.

## APIs And Data Defined

The API surface is macro-only. This chunk exports symbolic names for MMIO register offsets; it does not define C functions, types, structs, enums, variables, inline helpers, or bit masks.

The dominant macro prefixes are:

- `mm*`: memory-mapped register offsets used by AMDGPU display register access helpers.
- `ix*`: indexed/sub-register constants, mostly for Azalia codec/control tables and audio descriptors.

The generated alias pattern is central to this range. Many generic names point at instance 0 and are followed by instance-qualified names for the same register:

- `mmPLL_REF_DIV` and `mmBPHYC_PLL0_PLL_REF_DIV` both map to `0x1700`, while PLL1 and PLL2 aliases are at `0x172a` and `0x1754`.
- `mmUNIPHY_TX_CONTROL1` and `mmBPHYC_UNIPHY0_UNIPHY_TX_CONTROL1` both map to `0x48c0`, while UNIPHY1..6 repeat at `0x48e0`, `0x4900`, `0x4920`, `0x4940`, `0x4960`, and `0x4980`.
- `mmDPG_PIPE_ARBITRATION_CONTROL1` and `mmDMIF_PG0_DPG_PIPE_ARBITRATION_CONTROL1` both map to `0x1b30`, while DMIF_PG1..6 repeat at `0x1d30`, `0x1f30`, `0x4130`, `0x4330`, `0x4530`, and `0x4730`.
- `mmBLND_CONTROL` and `mmBLND0_BLND_CONTROL` both map to `0x1b6d`, with BLND1..6 using the same pipe bases as DMIF page groups.
- `mmXDMA_MSTR_PIPE_CNTL` and `mmXDMA_MSTR_PIPE0_XDMA_MSTR_PIPE_CNTL` both map to `0x400`, with pipe1..5 repeated at `0x410`, `0x420`, `0x430`, `0x440`, and `0x450`.

Several address families use paired index/data registers:

- Azalia immediate command output/input interfaces expose index and data macros that share the same address value (`0x18`) in multiple root/endpoint naming forms.
- `mmAZALIA_STREAM_INDEX`/`mmAZALIA_STREAM_DATA` are repeated for streams 0..15, with streams 0..7 at `0x1780..0x178f` and streams 8..15 at `0x59c0..0x59cf`.
- `mmAZALIA_F0_CODEC_ENDPOINT_INDEX`/`DATA` are repeated for endpoint 0..7 at 4-register strides from `0x17a8`.
- `mmAZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX`/`DATA` are repeated for input endpoint 0..7 at 4-register strides from `0x59d4`.
- DCO, BLND, CNV, DC I2C, and XDMA test/debug blocks expose index/data pairs intended for indirect debug access.

## Control Flow

There is no runtime control flow in this chunk. The only visible compile-time control flow is the terminal `#endif`, which closes the include guard opened earlier in the file.

Runtime control flow is external. AMDGPU display, audio, I2C, HPD, and XDMA code includes this header, selects one or more of these macros, and passes the resulting numeric offsets to register access helpers. For replicated hardware blocks, call sites can either use the instance-specific aliases directly or compute addresses from a base macro plus a known stride. This chunk encodes those bases and validates the intended stride pattern, but it contains no access sequencing, locking, polling, timeout, or error-handling logic.

## State And Data Effects

This chunk has no C storage and no direct side effects. It still models hardware state by naming the offsets through which other code mutates or observes state:

- PLL and PPLL registers control divider, spread-spectrum, digital spread, analog, voltage-regulator, update-lock, and debug state for display clock generation.
- UNIPHY registers control transmitter lanes, power, PLL setup, spread spectrum, synchronization, test/BIST, TMDS/DP-related state, TPG seed/control, and debug output for physical display links.
- DMIF page registers control display memory fetch arbitration, watermark masking, urgency, DPM, stutter, NB p-state handling, repeater programming, and per-pipe debug.
- Azalia registers represent HD-audio controller, codec, converter, pin, stream, endpoint, CRC, DMA, DTO, payload, power, and interrupt/status state.
- BLND registers represent per-pipe blending control, update state, underflow interrupt state, vertical update locking, and debug access.
- CNV/WB registers represent writeback enable/configuration, color-conversion matrices, clamps, CRC tests, input selection, debug, and reset state.
- HPD registers represent hotplug interrupt status/control, HPD control, DisplayPort fast-train control, and toggle filtering.
- DC I2C/DDC/generic I2C registers represent hardware and software I2C transaction state for display connector discovery and EDID reads.
- XDMA registers represent peer/display DMA client configuration, surface tiling/base/pitch/addressing, urgency, NACK/status, performance measurement, master pipe commands, slave channel state, and remote GPU address programming.

Because these are raw offsets, correct state behavior depends on consumers using the matching mask/shift definitions from adjacent generated mask headers and honoring hardware sequencing rules outside this file.

## Dependencies

This chunk depends only on the C preprocessor for definition, but consumers depend on the wider AMDGPU display register framework:

- Other generated DCE 10.0 headers define field masks, shifts, and register list tables. This file supplies offsets only; bitfield semantics are outside this chunk.
- AMDGPU display code commonly includes `dce_10_0_d.h` together with matching `*_sh_mask.h` or related ASIC register headers before using `RREG32`, `WREG32`, indexed-register helpers, or display-engine abstractions.
- The naming and offset patterns imply generated input from AMD ASIC register databases; manual edits should be treated as generator drift unless corresponding source data changes.
- Audio users must distinguish `mm` Azalia controller offsets from `ix` codec/index constants. Some visible values intentionally overlap across address spaces, such as `mmAZROOT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_INDEX`, `mmAZROOT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_DATA`, and indexed codec verbs.
- I2C/HPD users depend on connector routing data and display topology outside this header to map connector instances to HPD/DDC register blocks.
- XDMA users depend on cross-device DMA setup, GPU address allocation, tiling definitions, PCIe/BIF behavior, and synchronization code outside this chunk.

## Risks And Invariants

The main invariant is that generic aliases identify instance 0 for repeated hardware blocks. Code that treats generic `mmPLL_*`, `mmUNIPHY_*`, `mmDPG_*`, `mmBLND_*`, `mmDC_HPD_*`, or `mmXDMA_MSTR_*` names as instance-independent can accidentally program only block 0.

Stride patterns are part of the ABI:

- PLL0/1/2 blocks are separated by `0x2a` register slots for the visible PLL/PPLL aliases.
- UNIPHY0..6 blocks are separated by `0x20` register slots.
- DMIF/BLND pipe bases follow `0x1bxx`, `0x1dxx`, `0x1fxx`, `0x41xx`, `0x43xx`, `0x45xx`, and `0x47xx`; this is not a single uniform arithmetic sequence across the pipe2-to-pipe3 transition.
- HPD0..5 registers are separated by `0x8` register slots from `0x1898`.
- XDMA master pipes use `0x10` register-slot strides; XDMA slave channels use `0x8` register-slot strides.

Several symbols intentionally share the same numeric value because the hardware uses register overlays, index/data windows, or different software naming domains. Deduplicating these macros by value or assuming value uniqueness would lose semantic information.

Some address ordering is not strictly monotonic by line. For example, `mmDCO_SOFT_RESET` and `mmDIG_SOFT_RESET` appear after `mmDCO_POWER_MANAGEMENT_CNTL` but have offsets `0x1871` and `0x1872`, while nearby stereo/debug registers use `0x186e..0x1870`. Tools that infer register ranges from line order rather than numeric values can produce wrong spans.

The chunk closes the header. Any automated merge or chunk synthesis must account for this terminal guard and avoid appending later chunk content after line 7358.

## Unresolved Cross-Chunk References

- The include guard opening, license/generation banner, and earlier register families for DCE 10.0 are outside this chunk.
- Bitfield masks and shifts for all registers named here are outside this file or in other generated headers; this chunk cannot explain individual register field meanings beyond the names.
- Earlier chunks likely define related display pipe, timing, cursor, surface, GRPH, SCL, viewport, DIG, and VGA register offsets used with the DMIF/BLND/DCFE/HPD state exposed here.
- Driver call sites that sequence PLL programming, UNIPHY link training, Azalia codec setup, I2C transactions, HPD interrupt handling, writeback configuration, and XDMA transfers are outside this header.
- The generator/source register database that establishes whether every alias is valid for every DCE 10.0 ASIC variant is not visible in the chunk.
