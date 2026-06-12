# Chunk Research: chunk_4a8729db800f_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`  
Line range: 10416-12945

## Scope

This chunk is a generated-style register offset section from the AMD DCN 2.0 offset header. It contains only preprocessor constants: one `mm...` register-offset macro plus one matching `..._BASE_IDX` macro for each visible register. There are no C functions, structs, enums, storage objects, inline helpers, or executable statements.

Within the requested range, there are 2,422 `#define` lines: 1,211 register offset macros and 1,211 `_BASE_IDX` macros. All visible `_BASE_IDX` values are `2`, so consumers combine these symbolic offsets with the SOC15 display base segment selected by base index 2.

The chunk begins in the tail of the HPD0 block at `mmHPD0_DC_HPD_TOGGLE_FILT_CNTL` and ends in the middle of the DCIO UNIPHY0 reserved macro range at `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED12_BASE_IDX`.

## APIs And Register Constants

The exported API is the macro namespace consumed by DCN 2.0 display code and low-level AMDGPU register access helpers. Each visible register follows this shape:

```c
#define mmREGISTER_NAME       0x....
#define mmREGISTER_NAME_BASE_IDX 2
```

Major address blocks and register families visible in this chunk:

- HPD hot-plug detect blocks: tail of HPD0 plus complete HPD1 through HPD5 blocks. Each complete HPD instance exposes interrupt status/control, HPD control, fast-training control, and toggle-filter control registers. HPD1 starts at offset `0x1f1c`; HPD5 ends at `0x1f40`.
- DC performance monitor instance: `DC_PERFMON20` counter control, counter state, perfmon control, current-value, high, and low registers at offsets `0x1f44` through `0x1f4c`.
- DisplayPort AUX blocks: `DP_AUX0` through `DP_AUX5`, each with 19 registers for AUX control, software control/status/data, line-status data, DPHY TX/RX controls and status, GTC sync control/status, and PHY wake control. The visible AUX offsets run from `0x1f50` through `0x1ff2`.
- DIG encoder blocks: `DIG0` through `DIG5`, each with 88 registers. These include DIG front-end control, output CRC, clock/test/random patterns, FIFO status, HDMI packet/control/status registers, AFMT audio/infoframe/CRC/status registers, TMDS controls, DIG back-end enable/control, DIG version/lane enable, AFMT control, and force-disable. DIG0 spans `0x2068` through `0x20f7`; DIG5 spans `0x2568` through `0x25f7`.
- DisplayPort link blocks: `DP0` through `DP5`, each with 72 registers. These cover DP link control, pixel format, MSA colorimetry/misc/timing parameters, video stream and timing, link framing, DPHY training/scrambling/CRC/MST/fast-training, secondary-data packet/audio controls, MSE/SAT controls and status, MSO, DSC, metadata transmission, bytes-per-pixel, and ALPM. DP0 spans `0x2108` through `0x215d`; DP5 spans `0x2608` through `0x265d`.
- DCIO shared block: generic DC registers, reference clock control, UNIPHY A-F link and channel crossbar controls, write-command delay, pin straps, LVTMA panel power sequence controls, backlight PWM controls, genlock/swaplock pad controls, DCIO clock/soft reset, and AUX impedance calibration, at offsets `0x2868` through `0x28a4`.
- DCIO chip GPIO block: generic GPIO, DDC1-DDC6, DDCVGA, GENLK, HPD, PWRSEQ, pad-strength, AUX, TX/RX enable, pull-up enable, and AUX/I2C pad power registers at offsets `0x28c8` through `0x291e`.
- Start of DCIO UNIPHY0 reserved macro block: `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED12`, offsets `0x2928` through `0x2934`.

The DIG and DP blocks are strongly instance-regular. Instance base comments advance by `0x400` for `DIGn`/`DPn`, while their encoded register offsets advance by `0x100` per instance for the visible offset macros. The AUX comments advance by `0x70` per AUX instance, while the visible offset macros advance by `0x1c` per instance with sparse holes before `AUX_PHY_WAKE_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The file-level include guard is outside the requested lines, and this range contains no preprocessor conditionals.

Compile-time behavior is simple macro substitution:

1. A DCN 2.0 translation unit includes `dcn/dcn_2_0_0_offset.h`.
2. Register-list macros or direct register access code reference symbols such as `mmDP0_DP_LINK_CNTL` and `mmDP0_DP_LINK_CNTL_BASE_IDX`.
3. AMDGPU/DC register helpers combine the base index, ASIC IP base table, and offset to produce the final MMIO address used for reads or writes.
4. The paired `dcn_2_0_0_sh_mask.h` header supplies field shift/mask constants for the same register names when callers need read/modify/write field operations.

Actual sequencing, locking, polling, interrupt acknowledgement, link training, AUX transactions, and GPIO manipulation are performed by external driver code. This header only names numeric addresses.

## State And Data Effects

The header itself has no state effects. It allocates no memory, stores no data, reads no hardware, and writes no hardware.

The constants indirectly describe hardware state surfaces for DCN 2.0:

- HPD registers represent connector hot-plug status, interrupt control, debounce/toggle filtering, and fast-training signaling.
- AUX registers represent DisplayPort sideband transaction control/status/data, AUX PHY controls, wake behavior, and GTC sync state.
- DIG registers represent HDMI/DVI-style encoder state, audio formatting, infoframe/generic packet transmission, TMDS state, CRC/test pattern state, and lane/back-end enablement.
- DP registers represent main-link programming, video stream attributes, link training, secondary packet/audio transport, MST/MSE scheduling, DSC, metadata, MSO, and ALPM.
- DCIO and GPIO registers represent PHY routing, link crossbars, pin straps, clock/reset state, panel power sequencing, backlight PWM, DDC/AUX/HPD pads, and related pad strength/pull-up controls.
- UNIPHY reserved registers expose raw macro-control slots that may be used by low-level bring-up, diagnostics, or generated register dumps even when not directly consumed by common code paths.

Incorrect offset or base-index values would not fail locally in this header; they would route later driver reads/writes to the wrong MMIO register.

## Dependencies

Visible and structural dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h` is the paired field-layout header. It provides `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants for registers whose offsets are named here.
- DCN 2.0 source files include this offset header directly, including `display/dmub/src/dmub_dcn20.c`, `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`, `display/dc/resource/dcn20/dcn20_resource.c`, `display/dc/gpio/dcn20/hw_factory_dcn20.c`, and `amdgpu/gmc_v10_0.c`.
- SOC15/AMDGPU register-access infrastructure supplies the actual IP base address tables and read/write helpers. The `_BASE_IDX` values in this chunk are only an index into that larger addressing model.
- Consumer register-list macros depend on exact symbol names. For example, generated or hand-written code can construct register descriptors from `mmDP0_DP_LINK_CNTL` plus `mmDP0_DP_LINK_CNTL_BASE_IDX`; renaming a macro is an API break even if the numeric value is unchanged.
- The address-block comments are metadata for humans and generated-file validation. They are not consumed by the C preprocessor, but they encode the hardware block grouping used to reason about instance patterns.

Related DCE headers contain similarly named registers at different offsets. That makes ASIC-family selection important: mixing `dcn_2_0_0_offset.h` with a different generation's shift/mask or register table can silently address the wrong hardware.

## Risks And Invariants

- Offset/base-index pairing is the core invariant. Every visible `mm...` macro has an adjacent `mm..._BASE_IDX` macro, and in this chunk the base index is consistently `2`. Missing or mismatched pairs would break SOC15 register descriptor construction.
- Instance regularity is important for generated tables. HPD, AUX, DIG, and DP blocks repeat across instances with predictable names and offsets; a single wrong instance suffix or copied offset can redirect link/encoder programming to a sibling connector.
- The chunk starts after the HPD0 block begins. A reader of this chunk alone sees only `HPD0_DC_HPD_TOGGLE_FILT_CNTL`, not HPD0 interrupt/control registers.
- The chunk ends before the UNIPHY0 reserved range is complete. `RESERVED13` and later UNIPHY0 registers are outside the requested lines.
- DP and DIG blocks contain registers used in sensitive display bring-up paths, including link training, stream timing, DSC, metadata packets, audio transport, TMDS, and lane enablement. Wrong offsets can produce blank displays, link-training failures, incorrect audio/infoframes, bad CRC diagnostics, or hard-to-debug power-state issues.
- HPD and GPIO offsets affect interrupt handling and connector/pad routing. Errors here can cause missed hot-plug events, stuck interrupts, broken DDC/AUX communication, or incorrect power-sequence/backlight behavior.
- Reserved UNIPHY macro-control registers are especially risky to hand-edit: their names carry little semantic information, so validation depends almost entirely on generator output or hardware register databases.
- Macro namespace is global after inclusion. The header is protected at the file level, but it cannot protect a translation unit from including incompatible ASIC offset headers that define the same `mm...` names differently.

## Unresolved Cross-Chunk References

- Lines before 10416 contain the file license, include guard, earlier DCN 2.0 register blocks, and most of the HPD0 block. HPD0 is incomplete in this chunk.
- The matching bitfield definitions for visible registers are outside this file in `dcn_2_0_0_sh_mask.h`.
- Lines after 12945 complete the `dce_dc_dcio_dcio_uniphy0_dispdec` block with `RESERVED13` through `RESERVED47`, then continue into additional UNIPHY instances and later DCN 2.0 offset blocks.
- The file's final `#endif` is outside this chunk.
- Runtime behavior for AUX transfers, HPD IRQ processing, DP link training, DIG/HDMI packet programming, GPIO/DDC access, power sequencing, and register polling is defined in DCN 2.0 driver sources, not in this generated offset range.
- Hardware truth for these numeric offsets is not derivable from this chunk alone; it must be validated against AMD's register database or the generator that produced the header.
