## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

**Purpose:** Partial view of a generated-style AMDGPU DCN 3.1.4 register offset header. It maps symbolic register names to numeric MMIO/register offsets plus matching `_BASE_IDX` selectors. This chunk covers DisplayPort/HDMI high-performance output blocks, MPC/MPCC color/composition blocks, ABM backlight blocks, DPIA MU, and HDA audio controller/endpoint aliases.

**Important symbols/configuration:**
- HPO DP stream encoder 3: `regDP_STREAM_ENC3_*`, `regAPG3_*`, `regDME8_*`, `regVPG8_*`, `regDP_SYM32_ENC3_*`.
- MPC/MPCC composition: `regMPCC0_*` through `regMPCC3_*`, with repeated top/bottom selection, gain, background color, memory power, and status registers.
- MPCC output gamma blocks: `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`, including LUT index/data/control, RAMA/RAMB piecewise region controls, offsets, gamut remap modes, and remap coefficients.
- MPC global/output color controls: `regMPC_*`, `regMPC_OUT0_*` through `regMPC_OUT3_*`, CRC, soft reset, pending status, update locks, output muxes, denorm clamps, and CSC coefficients.
- RMU/color LUT blocks: `regMPC_RMU0_*`, `regMPC_RMU1_*`, including shaper LUTs and 3D LUT programming registers.
- ABM blocks: `regABM0_*` through `regABM3_*`, covering PWM/user/ambient/target/current levels, ACE controls, luma statistics, histogram bins/results, and master lock.
- Audio/HDA aliases: `regAZCONTROLLER1_*`, `regAZENDPOINT1_*`, `regAZINPUTENDPOINT1_*`; several names intentionally share the same offset.
- `_BASE_IDX` is consistently `2` for the visible HPO DP stream encoder 3 region before MPC, and `3` for the later MPC/HPO/ABM/DPIA/HDA regions.

**Dependencies:** This header depends on consumers using the exact macro naming convention expected by AMD display register tables and access macros. It provides offsets only; field masks/shifts and register programming logic must come from other headers/source not shown here.

**Integration role:** These definitions are ABI/binary-tooling-relevant for low-level GPU display programming: wrong offsets would make the driver read/write incorrect hardware registers. The address block comments document hardware grouping and base addresses, while the macros provide compact indexed offsets consumed by driver register lists.

**Risks:**
- The chunk starts mid-token (`ne regDP...`), so the first visible line is incomplete and should not be treated as valid standalone source.
- Many registers are repeated by instance with predictable offsets; manual edits are high risk because a single typo can silently target the wrong display pipe/color/audio block.
- Some symbolic registers intentionally alias the same numeric offset, especially HDA CORB/RIRB/immediate command registers; deduplication tools must preserve names, not just values.
- The file ends with `#endif`, but the opening guard is outside this chunk.

**Study notes:** Read this as a hardware register map, not executable logic. The useful patterns are address-block grouping, instance suffixes (`0..3`, `8`, `9`, `22`, `23`), and paired `regNAME`/`regNAME_BASE_IDX` macros. For compiler or tooling work, this is a dense macro corpus useful for testing preprocessing, symbol indexing, duplicate-value handling, and generated-header navigation.
