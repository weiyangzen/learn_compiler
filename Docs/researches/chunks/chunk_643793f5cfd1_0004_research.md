# Chunk Research: chunk_643793f5cfd1_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 7641-10219

## Scope and Role

This chunk is a middle slice of the AMD DCE 12.0 register offset header. It contains generated-style C preprocessor constants only: no functions, structs, enums, conditionals, include directives, or executable code.

The visible range defines 2,415 `#define` entries:

- 1,207 register offset macros, from `mmDCP5_GRPH_FLIP_RATE_CNTL` through `mmDP0_DP_HBR2_EYE_PATTERN`.
- 1,208 `_BASE_IDX` companion macros. The extra base-index macro is caused by the line-range boundary: `mmDCP5_DVMM_PTE_ARB_CONTROL` is on line 7640, immediately before this chunk, while `mmDCP5_DVMM_PTE_ARB_CONTROL_BASE_IDX` is line 7641.

Every visible `_BASE_IDX` macro has value `2`. Register offset values in the chunk run from the DCP5 tail at `0x0fd4` through the early DP0 block at `0x192a`.

## Visible API Surface

The chunk exports compile-time register offset names for DCE 12.0 display hardware. The macro API follows the local AMD register-header convention:

- `mm<block>_<register>` gives a register offset token used by display register access tables and helpers.
- `mm<block>_<register>_BASE_IDX` gives the register base-index selector used with that offset.

Major visible address-block groups are:

- Tail of `DCP5`: graphics flip, GSL, line-buffer gap, stereoscopic flip, hardware rotation, XDMA recovery/underflow registers, regamma LUT/control regions, alpha control, and surface counters.
- Display pipe 5 blocks at base address `0x2800`: `LB5`, `DCFE5`, `DMIF_PG5`, `SCL5`, `BLND5`, `CRTC5`, and `FMT5`.
- Virtual/secondary display blocks for instance 0 and 1: `UNP0/1`, `LBV0/1`, `SCLV0/1`, `COL_MAN0/1`, `DCFEV0/1`, `DMIFV_PG0/1`, `BLNDV0/1`, and `CRTCV0/1`.
- Performance-monitor blocks: `DC_PERFMON8`, `DC_PERFMON11`, `DC_PERFMON12`, and `DC_PERFMON2`.
- Hot-plug detect blocks `HPD0` through `HPD5`.
- DisplayPort AUX blocks `DP_AUX0` through `DP_AUX5`.
- Start of digital output block `DIG0`, including output CRC, pattern generation, HDMI, AFMT audio/infoframe, TMDS, backend, and lane-enable registers.
- Start of DisplayPort stream/link block `DP0`, ending at `DP_HBR2_EYE_PATTERN` in this chunk.

The header is included by DCE 12.0 display code such as `dce120_timing_generator.c`, `irq_service_dce120.c`, `dce120_hwseq.c`, DCE 12.0 GPIO code, DCE 12.0 resource setup, and `amdgpu/gmc_v9_0.c`.

## Control Flow

There is no runtime control flow in this chunk. It contributes preprocessor symbols that are compiled into consumers.

The effective control flow lives in code that includes this header and uses these macros in register-access paths. Typical consumers build ASIC-specific register tables or issue MMIO reads/writes through AMDGPU display helpers. The sequence and side effects of operations such as flips, CRTC timing updates, HPD interrupt handling, AUX transactions, HDMI/DP setup, regamma programming, and performance counter sampling are not encoded in this file.

## State and Data Model

This chunk models hardware register address state, not software-owned mutable state. The constants identify DCE 12.0 display decode registers across multiple repeated display-pipe instances and link/output instances.

Important visible hardware-state domains include:

- Plane, cursor, gamma, memory, flip, XDMA, and alpha state in the DCP5 tail.
- Line-buffer format, memory, vline/vblank status, keying, urgency, and MVP flip state in `LB5` and `LBV*`.
- Front-end clock, reset, memory power, flush, and miscellaneous state in `DCFE5` and `DCFEV*`.
- DMIF arbitration, urgency, chunk sizing, stutter, buffer, and prefetch controls in `DMIF_PG5` and `DMIFV_PG*`.
- Scaler tap coefficients, viewport, recout, mode, clipping, cursor filter, and autodetect controls in `SCL5` and `SCLV*`.
- Blend control, update, and black-color state in `BLND5` and `BLNDV*`.
- CRTC timing, counters, blanking, stereo, static screen, master update, CRC, trigger, manual force, underflow, and interrupt/status registers in `CRTC5` and `CRTCV*`.
- Color-management gamut/remap and input CSC tables in `COL_MAN0/1`.
- HPD control, interrupt, RX interrupt timer, and toggle filter timer state in `HPD0` through `HPD5`.
- AUX software-control, arbitration, interrupt, status, data, DPHY, and GTC sync registers in `DP_AUX0` through `DP_AUX5`.
- DIG/HDMI/AFMT/TMDS output registers and early DP0 link/video stream registers.

The macros do not describe reset values, permissions, field widths, clear-on-write behavior, timing requirements, or register side effects. Those semantics come from sibling shift/mask headers, display driver code, and hardware documentation.

## Dependencies

- The file is guarded by `_dce_12_0_OFFSET_HEADER` and depends only on the C preprocessor for this chunk.
- Field-level interpretation depends on sibling DCE 12.0 mask/shift headers, especially `dce_12_0_sh_mask.h`, because this offset header gives register addresses but not bit masks.
- Runtime access depends on AMDGPU display register helpers and ASIC-specific register lists/macros in DCE 12.0 display code.
- Correct use depends on matching DCE 12.0 offsets with the intended ASIC generation. Nearby DCE/DCN headers define many similarly named registers with different numeric offsets.
- Repeated block instances depend on surrounding code mapping logical pipes, links, HPD pins, and AUX engines to the right `mm*` prefix.

## Risks and Invariants

- Manual edits are high risk. A wrong offset or wrong `_BASE_IDX` value can compile cleanly while directing reads or writes to the wrong hardware register.
- Offset/base-index pairs are an invariant. Each visible register macro normally has a companion `_BASE_IDX` macro with value `2`; this chunk starts with one unmatched `_BASE_IDX` because the register macro is in the previous chunk.
- Many repeated blocks have near-identical names and layouts across instances, such as `HPD0`-`HPD5`, `DP_AUX0`-`DP_AUX5`, and virtual pipe instance 0/1 blocks. Copying a macro from the wrong instance can select the wrong physical link, pipe, or hot-plug block.
- The chunk combines control, status, interrupt, counter, LUT/table, data, and pattern-test registers. The offset header cannot prevent consumers from applying write sequences to status-only registers or ignoring required ordering around latches, updates, and interrupts.
- `DIG0` and `DP0` registers affect external display signaling and audio/video packetization. Incorrect offsets in this area can break link training, HDMI/DP infoframes, audio, CRC diagnostics, or lane/backend enable sequencing.
- The visible address-block comments include base-address annotations, but the macro values are the actual exported constants consumed by code. Consumers should not recompute offsets from the comments.

## Unresolved Cross-Chunk References

- Line 7641 is the base-index companion for `mmDCP5_DVMM_PTE_ARB_CONTROL` on line 7640, outside this chunk. The beginning of the `DCP5` address block and many earlier DCP5 register offsets are in previous chunks.
- The visible `DCP5` section starts mid-block and does not include its `addressBlock` comment inside this range.
- The `DP0` block starts at lines 10194-10195 but continues after line 10219 with `mmDP0_DP_VID_MSA_VBID`, DP DPHY controls, secondary-data/audio packet registers, and MSE status registers in the next chunk.
- Full field semantics for all registers require matching mask/shift definitions from sibling headers outside this chunk.
- Actual call-site behavior for programming these registers is outside the chunk in DCE 12.0 display, GPIO, IRQ, resource, timing-generator, hardware-sequencer, and memory-controller code.
