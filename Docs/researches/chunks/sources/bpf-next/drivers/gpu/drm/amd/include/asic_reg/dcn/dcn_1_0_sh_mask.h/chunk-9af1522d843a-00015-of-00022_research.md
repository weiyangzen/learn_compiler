## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

This chunk is a pure register-bitfield definition slice for DCN 1.0 display I/O blocks. It encodes `__SHIFT` and `__MASK` macros for several replicated hardware instances: `DIG3`/`DP3`, `DIG4`/`DP4`, and the beginning of `DIG5`. The visible content is hardware-description data, not executable logic.

Important symbol groups:
- `DIG3_AFMT_*`, `DIG4_AFMT_*`, `DIG5_AFMT_*`: audio formatter control/status, IEC-60958 channel-status fields, audio CRC, ramp/test controls, VBI/generic packet controls, audio infoframe/MPEG/generic payload packing, and ISRC payload words.
- `DIG{3,4,5}_DIG_*`: digital front-end/back-end enable, source select, lane enable, FIFO status, CRC/test-pattern generation, TMDS control characters, sync patterns, and lane modulation settings.
- `DIG{4,5}_HDMI_*`: HDMI control/status, ACR packet programming, audio/VBI/infoframe/generic packet scheduling, GC/AVMUTE control, deep-color/scrambling flags.
- `DP3_*`, `DP4_*`: DisplayPort link/video/DPHY/secondary-data/MST-like scheduling registers, including link status, pixel format, MSA timing fields, framing, TU/steering FIFO overflow flags, training pattern selection, scrambler/PRBS/CRC controls, secondary packet enables, and MSE/MSO/DSC-related knobs.

Configuration patterns and structure:
- Each field is represented by paired macros like `FOO__BAR__SHIFT` and `FOO__BAR_MASK`.
- `// addressBlock:` comments mark hardware block boundaries such as `dce_dc_dio_dp3_dispdec` and `dce_dc_dio_dig4_dispdec`.
- Instance replication is explicit rather than parameterized: the same register families are duplicated for `DIG3/4/5` and `DP3/4`, indicating per-pipeline hardware programming.
- Audio packet payload definitions are byte-granular (`AFMT_GENERIC_0..7`, `AFMT_ISRC*`, `AFMT_MPEG_INFO*`), which is important for exact wire-format packing.

Dependencies and integration role:
- This header depends on consumers that compose MMIO register values from these masks/shifts; by itself it only supplies constants.
- It is likely paired with matching register-address headers and low-level display driver code that reads/writes DIG/DP/HDMI blocks for each output pipeline.
- The macros are ABI-relevant to hardware programming: changing names, values, or instance mapping would directly affect register encoding.

Risks visible in this slice:
- High copy/paste surface area: repeated DIG/DP instances make silent per-instance mismatches easy.
- No type safety or namespace isolation beyond macro naming; collisions or misuse are possible in large preprocessor-heavy code.
- Partial-chunk hazard: `DIG5` content is truncated mid-definition, so this slice should not be treated as complete coverage of that instance.
- The data is semantically dense and hardware-specific; bugs would likely appear as wrong bit placement rather than compile failures.

Study notes:
- Read this as a hardware map, not algorithmic code.
- The most useful anchors are the block prefixes (`AFMT`, `HDMI`, `DPHY`, `MSE`, `MSA`, `DIG_FE/BE`) and instance numbers (`3`, `4`, `5`).
- Repetition across `DIG3`/`DIG4` and `DP3`/`DP4` is a quick way to identify the canonical register families and per-link duplication model.
