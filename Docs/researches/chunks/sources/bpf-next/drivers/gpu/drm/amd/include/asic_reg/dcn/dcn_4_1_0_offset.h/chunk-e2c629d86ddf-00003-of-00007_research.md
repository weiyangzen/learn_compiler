## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

This chunk is a generated-style AMD DCN 4.1.0 register-offset header. It contains only preprocessor constants mapping symbolic register names to numeric offsets and matching `*_BASE_IDX` values. The visible region is focused on display pipeline color/gamma, DPP top, MPC/MPCC, OGAM, and MCM blocks.

Important symbol groups:

- `regCM3_CM_*`: color-management/gamma-correction registers for CM instance 3, including `GAMCOR` LUT index/data/control, RAM A/B region programming, HDR multiplier, memory power, dealpha, coefficient format, and debug index/data. These use `BASE_IDX 2`.
- `regDPP_TOP3_*`: DPP top control, soft reset, CRC values/control, and host-read control for DPP top instance 3. These also use `BASE_IDX 2`.
- `regMPCC0_*` through `regMPCC3_*`: MPCC blender/compositor controls, top/bottom selectors, OPP routing, gains, background color, memory power, and status. These use `BASE_IDX 3`.
- `regMPC_*` and `regADR/CFG/CUR_VUPDATE_LOCK_SET*`: MPC-level clock/reset/CRC/host-read/pending-status and update-lock routing registers, plus HUBP 3DLUT fast-load config/bias-scale entries.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`: per-MPCC output gamma blocks with LUT index/data/control, RAM A/B segmented curve programming, and gamut-remap coefficient registers.
- `regMPCC_MCM0_*` through partial `regMPCC_MCM3_*`: movable color-management blocks containing shaper LUTs, 3DLUT controls/data, 1DLUT controls/data, first/second gamut-remap matrices, memory power, and 3DLUT fast-load status/select for earlier instances.

Dependencies are implicit rather than expressed through includes or types: consumers must use these macro names with AMDGPU/DCN register access helpers and matching mask/shift definitions from other generated headers. The `*_BASE_IDX` constants appear to select the register base/address space index used by those helpers; using the wrong base index would address the wrong hardware block even if the offset is correct.

Integration role: this header is ABI/binary-tooling-relevant because these numeric offsets define MMIO/register programming for a specific ASIC generation. Higher-level DCN display code likely builds register tables from these macros to initialize gamma curves, LUTs, color matrices, memory power states, CRC/debug paths, blending, and update locks.

Risks and cautions:

- The chunk begins and ends mid-file; the first visible line is a dangling `0x11b9`, and the final macro `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_C23_C24_A_BASE_IDX` is truncated with no value visible.
- The file has dense repeated patterns. Copy/paste or generator errors would be hard to detect visually, especially across instance offsets such as OGAM0-3 and MCM0-3.
- Offsets are hardware contracts. Renaming or renumbering a macro is not a refactor unless the hardware spec/generator source changes.
- Many register families have paired RAM A/B and RGB channel variants; callers must preserve channel/order semantics when mapping tables.

Study notes: treat this as data, not logic. The useful structure is in the naming convention: block instance (`CM3`, `DPP_TOP3`, `MPCC_MCM2`), functional unit (`OGAM`, `MCM`, `3DLUT`, `1DLUT`, `GAMUT_REMAP`), register purpose, and base index. When reading driver code that uses these constants, verify both the register macro and its `*_BASE_IDX` travel together.
