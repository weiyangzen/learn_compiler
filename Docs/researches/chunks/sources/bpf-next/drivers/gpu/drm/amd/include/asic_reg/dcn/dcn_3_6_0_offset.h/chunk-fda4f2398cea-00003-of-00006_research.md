## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

This chunk is a generated-style AMD DCN 3.6 register-offset header. It contains only C preprocessor `#define` constants mapping display hardware register names to numeric offsets plus paired `_BASE_IDX` selector values. There is no executable logic, type definition, include, or local validation visible in this partial view.

Important visible register groups:

- `regMPCC0_*` through `regMPCC3_*`: MPC compositor channel controls for top/bottom source selection, OPP binding, gains, background color, memory power, and status. Visible offsets are instance-strided: `0x0000`, `0x0015`, `0x002a`, `0x003f`.
- `regMPC_*`: global MPC configuration, reset, CRC, bypass background, pending status, vupdate lock sets, DWB mux, and perfmon selection.
- `regDC_PERFMON15_*`: performance counter/control registers using `_BASE_IDX 3`; the chunk begins after a `DC_PERFMON14` tail using `_BASE_IDX 2`.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`: output gamma and gamut-remap registers, including LUT index/data/control, RAM A/B piecewise region controls, offsets, slopes, and gamut remap matrix coefficients.
- `regMPCC_MCM0_*` through `regMPCC_MCM3_*`: color-management blocks with shaper LUTs, 3D LUT controls/data, 1D LUT controls/data, RAM A/B region programming, and memory power controls.
- `regMPC_OUT0_*` through `regMPC_OUT3_*`: output mux, denorm/clamp, and output CSC coefficient registers.
- `regABM0_*` and partial `regABM1_*`: adaptive backlight/PWM and histogram/luma-statistics registers. The chunk ends mid-definition for `regABM1_DC_ABM1_BL_MASTER_LOCK_BASE_IDX`.

Dependencies are purely preprocessor-level in this view. Consumers are expected to include this header and pass the symbolic offsets into AMD display register access helpers elsewhere. The paired `_BASE_IDX` macros are part of the register-addressing contract; most visible blocks use base index `3`, while the chunk starts with a preceding `DC_PERFMON14` tail using base index `2`.

Integration-wise, this file is ABI/binary-tooling relevant because these constants encode the hardware MMIO register map for the DCN 3.6 display pipeline. Incorrect offsets or base indices would cause reads/writes to target the wrong hardware registers, affecting display composition, color management, backlight behavior, CRC/perfmon diagnostics, or memory power control.

Risks and study notes:

- Treat as generated hardware data, not hand-authored business logic; manual edits are high risk.
- Repeated blocks use visible strides, which helps audit instance consistency: MPCC `0x15`, OGAM `0x5e`, MCM `0x90`, ABM visible `0x41`.
- The header exposes offsets only, not field masks/shifts or semantic bit meanings.
- Because this is a partial chunk, include guards, generation metadata, earlier/later blocks, and matching mask/shift definitions are not visible and should not be assumed from this snippet alone.
