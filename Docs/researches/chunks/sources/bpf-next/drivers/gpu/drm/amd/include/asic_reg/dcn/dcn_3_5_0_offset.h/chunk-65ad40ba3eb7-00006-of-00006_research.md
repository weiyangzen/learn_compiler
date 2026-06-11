## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`

Partial view of an AMD DCN 3.5.0 ASIC register-offset header. The visible code is entirely preprocessor definitions: each `reg...` macro maps a hardware register name to a hexadecimal register offset, and each paired `reg..._BASE_IDX` macro selects the register base index used by the driver’s register access layer.

Important visible register groups include:

- MPC / output color processing: `regMPC_OUT{0..3}_MUX`, denorm controls/clamps, output CSC mode and coefficient registers.
- DC perf monitors: `regDC_PERFMON15_*`, `regDC_PERFMON23_*`.
- HPO HDMI path: AFMT5 audio packet/infoframe registers, VPG5 generic packet registers, DME5, HDMI link/FRL/stream/TB encoder registers.
- ABM backlight/content-adaptive brightness blocks: repeated `regABM{0..3}_*` definitions for PWM levels, ACE thresholds/slopes, luma stats, histogram bins/results, and master lock.
- MPCC MCM color-management blocks: repeated `regMPCC_MCM{0..3}_*` definitions for shaper LUTs, 3D LUTs, 1D LUTs, RAMA/RAMB regions, offsets, slopes, and memory power control.
- DLPC: `regDLPC_*` power/count/snapshot/resync controls.
- DPIA: `regDPIA_MU_*`, per-port clock/reset/status controls, interrupts, timeout/status, performance counters.
- HDA audio: `regAZCONTROLLER1_*`, `regAZENDPOINT1_*`, `regAZINPUTENDPOINT1_*`.
- DIO/DPIA and DIG stream mapping: `regDIO_DPIA_MUX{0..3}_DIO_DPIA_MUX_CONTROL`, `regDIG{0..4}_STREAM_MAPPER_CONTROL`.

Dependencies are implicit: there are no includes, functions, structs, or type definitions in this chunk. Consumers are expected to include this header and combine these offsets with register-field headers or register access macros elsewhere. The `addressBlock` comments and `base address` comments document hardware block provenance but do not themselves participate in compilation.

Integration role is ABI/binary-tooling-relevant: these constants define the MMIO/register address contract between the AMD DRM display driver and DCN 3.5.0 hardware. Small numeric mistakes can redirect reads/writes to the wrong hardware register.

Risks and notes:

- The chunk begins mid-definition before `regMPC_CRC_RESULT_AR_BASE_IDX`, so the immediately preceding symbol name is unavailable.
- Many blocks are repetitive instance expansions. Copy/paste or generator errors would be hard to spot manually.
- `_BASE_IDX` values vary by block: many display blocks use `3`, DLPC and DIO/DIG use `2`, HDA controller/endpoint use `0`, and `regAZCONTROLLER1_WALL_CLOCK_COUNTER_ALIAS_BASE_IDX` uses `1`.
- Some HDA aliases intentionally share the same offset, e.g. several `CORB_*` and immediate command/interface macros map to `0x0000`, `0x0001`, or `0x0006`; consumers must rely on field definitions or access width/context to distinguish them.
- The visible file ends with `#endif`, confirming this is the tail of a guarded header, but the guard name is not visible in this chunk.
