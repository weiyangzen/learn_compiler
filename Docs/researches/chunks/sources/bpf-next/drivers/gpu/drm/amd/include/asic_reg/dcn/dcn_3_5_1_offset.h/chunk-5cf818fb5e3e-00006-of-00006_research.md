## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`

Partial view of a generated-style AMD DCN 3.5.1 ASIC register offset header. This chunk contains only preprocessor constants mapping symbolic register names to numeric offsets plus matching `_BASE_IDX` selector values. It ends the include guard with `#endif`.

Purpose: provide compile-time register identifiers for AMD display driver code that needs to access DCN display hardware blocks by symbolic name rather than raw offsets.

Important symbol groups visible:

- MPC/output color pipeline: `regMPC_OUT{0..3}_*`, CSC mode/coefficient registers, denorm clamp/control registers, pending/vupdate lock registers.
- Performance counters: `regDC_PERFMON15_*`, `regDC_PERFMON23_*`.
- HDMI/HPO blocks: `regAFMT5_*`, `regVPG5_*`, `regDME5_*`, `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL{0..3}`, `regHDMI_*`.
- ABM/backlight blocks: repeated `regABM{0..3}_*` sets for PWM levels, ambient/user/target/current/final duty cycle, ACE/LS/HG histogram and luminance statistics, sample rates, and master lock.
- MPCC MCM color-management blocks: repeated `regMPCC_MCM{0..3}_*` sets for shaper LUTs, 3D LUT, 1D LUT, RAMA/RAMB region controls, offsets, slopes, and memory power control.
- DLPC/DPIA/DIO/HDA audio: `regDLPC_*`, `regDPIA_MU_*`, `regAZCONTROLLER1_*`, `regAZENDPOINT1_*`, `regDIO_DPIA_MUX*`, `regDIG*_STREAM_MAPPER_CONTROL`.

Configuration pattern: every register macro has a companion `*_BASE_IDX`. Most display/HPO/MPC/DPIA entries use base index `3`; some DIO/DLPC entries use `2`; HDA controller/endpoint registers mostly use `0`, with `regAZCONTROLLER1_WALL_CLOCK_COUNTER_ALIAS_BASE_IDX` using `1`.

Dependencies/integration: this header is intended to be included by AMD DRM display code or register-table macros that combine `reg...` offsets and base indices with lower-level MMIO access helpers. The visible code has no functions, types, or runtime logic; its correctness depends entirely on matching the hardware register map.

Risks:

- Register aliases are intentional-looking in HDA blocks: several `AZCONTROLLER1_*` symbols share the same offset, e.g. CORB read/write pointer at `0x0000`, CORB control/status/size at `0x0001`, and immediate command fields at `0x0006`. Callers must rely on bitfield definitions elsewhere.
- The repeated ABM and MPCC MCM register families are easy to mis-index manually; suffix number and offset progression matter.
- A wrong `_BASE_IDX` is as dangerous as a wrong offset because access helpers likely use both values to resolve the actual register address.
- This chunk starts mid-file, so earlier include guards, generation metadata, and preceding register definitions are not visible.

Study notes: read this as hardware ABI data, not algorithmic code. The useful mental model is “symbolic register map by hardware block.” When tracing driver behavior, search for these exact `reg...` names in implementation files to find where a block is programmed, then pair this offset header with the corresponding mask/shift header for field-level meaning.
