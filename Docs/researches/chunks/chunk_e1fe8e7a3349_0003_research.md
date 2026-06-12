# Chunk Research: chunk_e1fe8e7a3349_0003

Source path: `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj_map.h`
Line range: 7751-11618

## Scope

This chunk is a data-only slice of the DRX39xyJ/DRX-J frontend hardware map. It contains C preprocessor constants for register addresses, bit offsets, widths, masks, reset/preload values, and symbolic field values. There are no functions, structs, typedefs, executable statements, or include directives in this range.

The visible map continues a `SCU_RAM_ORX_*` block from the previous chunk, covers ATV/QAM/VSB demodulator RAM registers and the generic SCU command/version area, then switches to several SIO register spaces: common SIO control, top-level ID/key registers, host-interface random-access RAM, host-interface trap/debug/control registers, clock-control registers, serial-access TX/RX registers, and the beginning of PDR pin/drive configuration.

This range contains 3,247 `#define` lines: 387 address macros ending in `__A`, 344 bit-position macros ending in `__B`, 732 width macros ending in `__W`, 731 mask macros ending in `__M`, 731 preload macros ending in `__PRE`, and 322 symbolic enum/value definitions.

## APIs And Data Defined

- The public API is a generated macro namespace used by the DRX-J driver. Top-level register macros follow the pattern `<REGISTER>__A`, `<REGISTER>__W`, `<REGISTER>__M`, and `<REGISTER>__PRE`; field macros add `<FIELD>__B`, `<FIELD>__W`, `<FIELD>__M`, and `<FIELD>__PRE`.
- `SCU_RAM_ORX_*` at addresses `0x831F07` through `0x831F47` defines out-of-band receiver gain, lock, frequency, phase, timing, equalizer, filter, and reset controls. It includes RF/IF gain limits, AGN/DGN/FRQ/PHA/TIM/EQU lock thresholds/windows/masks, frequency gain correction constants for 1544/2048/3088 kbps modes, and reset nibbles for CPH/CTI/KRN/KRP blocks.
- `SCU_RAM_ATV_*` at `0x831F48` through `0x831F73` defines analog-TV standard selection, detection and lock state, AGC mode bits, reserved slots, video/SIF gains, IIR/rate/local-oscillator tuning values, modulation control, KI limits, and default threshold values for specific standards or modulation polarity.
- `SCU_RAM_QAM_*` at `0x831F74` through `0x831FD6` defines QAM environment parameters, active status, FSM thresholds, loop-controller coefficients, equalizer CMA radii, control-enable bits, events, scheduled events, tasklets, AGC offsets, FSM/error/equalizer state, and reserved read/write words. Important symbolic fields include Annex A/B/C/D, QAM 16/32/64/128/256 constellations, interleave profiles, FSM target/active states, lock levels, and event bits.
- `SCU_RAM_VSB_*` at `0x831FD7` through `0x831FEA` defines VSB mode/control, notch threshold, reserved words, AGC power target, outer-loop cycle, field number, and segment number.
- `SCU_RAM_DRIVER_VER_*`, `SCU_RAM_PARAM_15` through `SCU_RAM_PARAM_0`, `SCU_RAM_COMMAND`, and `SCU_RAM_VERSION_*` at `0x831FEB` through `0x831FFF` define the SCU mailbox/command ABI. `SCU_RAM_COMMAND` combines a low-byte command with a high-byte standard selector, while `SCU_RAM_PARAM_0/1` expose common command results and standard/lock result values.
- `SIO_COMM_*` and `SIO_TOP_*` at `0x400000` and `0x410000` spaces define SIO execution state, interrupt request/status/mask/sticky registers, the top-level unlock/update key `0xFABA`, and JTAG ID words.
- `SIO_HI_RA_RAM_*` at `0x420010` through `0x42007F` defines two slave access slots, semaphore/result/command words, parameter words reused by multiple host-interface commands, I2C control, and eight virtual-block mapping entries with offsets.
- `SIO_HI_IF_*` at `0x430000` and `0x440000` spaces defines trap breakpoint/stack RAM, host-interface command execution states including `STEP`, stack pointer registers, breakpoint index, and breakpoint address.
- `SIO_CC_*` at `0x450000` and `0x450010` onward defines clock-control execution, PLL reference/lock/bypass controls, PLL test/lock status, clock delay/invert mode, power-down level/use-lock bits, soft reset bits, and update key.
- `SIO_SA_*` at `0x460000` onward defines serial-access execution, interrupt bits for TX end/TX buffer empty/RX end/RX buffer full, prescaler, TX data/length/command/status, and RX data/length/command/status.
- `SIO_PDR_*` at `0x7F0000` and `0x7F0010` through `0x7F002D` defines PDR execution plus monitor/fallback/SMA/UIO/PWM/OHW/I2S/GPIO/IRQ/OOB/MPEG-data pin configuration. Repeated pin config fields use `MODE`, `DRIVE`, `KEEP`, and `UIO` bit groups. The chunk ends inside `SIO_PDR_MD3_CFG`, after the `DRIVE__W` field.

## Control Flow

There is no local runtime control flow. The control-flow impact is indirect: C code includes this header and passes these numeric constants to DRX-J register access helpers.

Representative consuming flow visible in `drxj.c` is:

1. The driver includes `drxj_map.h`.
2. Higher-level operations prepare SCU command/parameter structures or raw register values.
3. Helpers such as `drxj_dap_read_reg16()` and `drxj_dap_write_reg16()` use `*__A` address macros to access device registers.
4. SCU command paths poll `SCU_RAM_COMMAND__A`, write composed command values such as `SCU_RAM_COMMAND_STANDARD_QAM | SCU_RAM_COMMAND_CMD_DEMOD_START`, and then interpret parameter/result registers.
5. Pin setup paths write PDR config addresses such as `SIO_PDR_MD3_CFG__A`.

The macro values therefore encode firmware and hardware protocol branches used elsewhere: demodulator reset/start/stop/get-lock commands, standard selection for ATV/QAM/VSB/OFDM/OOB/TOP, lock-state interpretation, serial-access TX/RX state, clock-control state, and PDR pin mode programming.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes by itself.
- Consumers use these constants to read and write hardware/firmware state. A wrong address or mask would redirect access to the wrong SCU RAM or SIO register.
- SCU demodulator state represented here includes ORX gain/lock tracking, ATV detection and AGC state, QAM constellation/interleave/rate/lock/event/FSM/equalizer state, VSB field/segment tracking, generic parameter registers, command register, and firmware version nibbles.
- SIO state represented here includes execution state machines, interrupt state/mask/sticky registers, virtual block mapping, host-interface access slots, clock/PLL/power/reset state, serial access buffers, and physical pin drive/keep/mode settings.
- Preload constants are part of the hardware configuration contract. Many default values are zero, but several are significant, including ATV/QAM standard constants, QAM threshold/radius defaults, SIO top/update key `0xFABA`, SIO HI RA defaults such as device ID `0x52` and block/bank `0x82`, parameter preload `0x95FF`, and PDR config defaults such as `0x10` or `0x50`.
- Some symbolic command IDs intentionally overlap by command group. For example QAM IRQ command values `0x80` through `0x85` share values with DEBUG command IDs `0x80` through `0x84`; the high-byte standard or caller context determines interpretation.

## Dependencies

- `sources/linux/drivers/media/dvb-frontends/drx39xyj/drxj.c` includes this header and directly uses representative macros from this chunk, including `SCU_RAM_COMMAND__A`, `SCU_RAM_COMMAND_STANDARD_*`, `SCU_RAM_COMMAND_CMD_*`, and `SIO_PDR_MD3_CFG__A`.
- Register I/O depends on driver helpers such as `drxj_dap_read_reg16()` and `drxj_dap_write_reg16()` in `drxj.c`; this header only supplies addresses, masks, and values.
- SCU command semantics depend on firmware running behind `SCU_RAM_COMMAND__A` and the parameter/result registers. The header exposes command IDs and result encodings but not the firmware implementation.
- The QAM, ATV, VSB, OOB, and SIO symbolic values are coupled to Linux DVB frontend mode-selection and tuning logic in the surrounding driver, but the policy and sequencing live outside this chunk.
- Related register maps, such as `sources/linux/drivers/media/dvb-frontends/drxk_map.h`, have similar SCU command/lock constants for another DRX family; they are useful for comparison but are not interchangeable contracts.

## Risks And Invariants

- Numeric fidelity is the main invariant. This generated map is a hardware ABI; changing a single address, width, mask, or symbolic value can break tuning, lock detection, interrupt handling, firmware commands, or pin configuration.
- Address macros and field masks must stay aligned. A `__B`/`__W`/`__M` mismatch can silently corrupt adjacent bits in multi-function registers such as `SCU_RAM_QAM_LOCKED`, `SCU_RAM_COMMAND`, `SIO_HI_RA_RAM_PAR_*`, `SIO_CC_PLL_MODE`, and the repeated `SIO_PDR_*_CFG` registers.
- Overlapping symbolic values are not automatically duplicates. Command values are reused across command groups, and lock/result encodings are reused across QAM/SCU parameter contexts.
- Reserved registers and `RSV_*` words should not be removed or repurposed casually; they preserve address spacing and may be required by firmware or future silicon variants.
- The PDR pin configuration block is repetitive and easy to copy incorrectly. Defaults differ by pin group: many GPIO/OOB configs preload `0x10`, while MPEG data pins preload `0x50` with `KEEP` default `0x40`.
- The requested line range starts after the address macro for `SCU_RAM_ORX_MER_MIN_DB__A`, leaving only its width/mask/preload visible. Chunk-local validation must treat that register as continued from the previous chunk.
- The requested line range ends in the middle of `SIO_PDR_MD3_CFG`; its `DRIVE__M`, `DRIVE__PRE`, `KEEP`, and `UIO` fields are outside this chunk. Chunk-local validation must not report the visible `DRIVE__W` as an incomplete definition without considering the next chunk.

## Unresolved Cross-Chunk References

- Lines before 7751 contain the file header, include guard, earlier register blocks, and the missing `SCU_RAM_ORX_MER_MIN_DB__A` address macro for the first visible register in this chunk.
- Lines after 11618 finish `SIO_PDR_MD3_CFG`, continue later PDR pin configuration registers, and eventually close the generated header.
- The exact SCU firmware behavior for each `SCU_RAM_COMMAND_CMD_*` value is not present in this header and must be inferred from `drxj.c` command sequencing and device firmware behavior.
- Bitfield helper macros, if any, that combine `__B`, `__W`, and `__M` definitions are outside this chunk.
- The full initialization order for ORX/ATV/QAM/VSB/SIO registers is outside this chunk in the surrounding driver code.
