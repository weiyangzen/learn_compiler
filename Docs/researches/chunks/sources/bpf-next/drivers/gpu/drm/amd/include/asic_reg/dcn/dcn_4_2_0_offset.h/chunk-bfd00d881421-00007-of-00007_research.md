## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`

This chunk is a hardware register-offset header for AMD DCN 4.2.0 display hardware. It contains only preprocessor constants: `reg...` names mapped to numeric register offsets, plus matching `..._BASE_IDX` constants, almost all set to `3`.

Important symbol groups visible:

- `regMPCC_MCM{1,2,3}_...`: per-MPCC color-management blocks, including shaper LUTs, 3D LUTs, 1D LUT RAM A/B controls, gamut remap coefficient registers, memory power control, and fast-load status/select.
- `regMPC_...`: MPC global control/status registers such as clock control, soft reset, CRC, pending status, vupdate lock sets, HUBP 3D LUT fast-load config, and DWB mux.
- `regHDMI_*`, `regAPG9_*`, `regVPG9_*`, `regDME9_*`, `regHPO_*`, `regDP_STREAM_MAPPER_*`: HPO HDMI/DP output path registers for stream encoding, transport block encoding, packet generation, FRL, link encoding, top-level control, and perf monitoring.
- `regABM{0,1,2,3}_...`: adaptive backlight management and PWM/luma/histogram control registers, repeated per instance.
- `regDPIA_*`: DPIA microcontroller/glue/perf/interrupt/timeout/status registers.
- `regAZ*`: HD Audio controller, endpoint, root, and stream descriptor registers. Several logical register names intentionally share the same address, reflecting subfields or aliases within the same hardware register.

Dependencies are implicit: other AMDGPU/DCN code will include this header and pair these offsets with field-mask/shift headers or register-access macros. This file itself has no functions, types, or includes visible in the chunk.

Integration role: this is ABI/binary-tooling-relevant hardware description data. Driver code depends on exact numeric offsets to perform MMIO/register access against DCN 4.2.0 ASICs. The repeated instance patterns let generic display code address similar blocks across MPCC MCM, ABM, AZ stream, and HUBP instances.

Risks:

- Offsets are magic hardware contract values; a wrong constant can program the wrong register.
- Duplicate numeric addresses are present and likely deliberate for packed registers or aliases, so deduplication would be unsafe.
- The chunk begins mid-definition and ends at `#endif`; header guard and earlier register ranges are not visible.
- The dense generated style makes manual edits risky. Changes should come from the same register-generation source used for the rest of AMD ASIC headers.

Study notes: read names structurally: `reg<block><instance>_<register>` plus `BASE_IDX`. Instance spacing is visible, for example MPCC MCM blocks progress through contiguous offset ranges, and AZ stream descriptors repeat every stream. Treat this file as data, not logic; behavior lives in the code that consumes these constants.
