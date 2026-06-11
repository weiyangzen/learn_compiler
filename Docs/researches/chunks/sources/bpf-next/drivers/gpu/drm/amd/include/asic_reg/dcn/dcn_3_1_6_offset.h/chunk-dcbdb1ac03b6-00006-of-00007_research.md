## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

This chunk is a generated AMD DCN 3.1.6 register-offset header. It contains only preprocessor constants mapping symbolic register names to MMIO/indirect-register offsets and `_BASE_IDX` selector values. There is no executable logic, type definition, or local validation in the visible portion.

Important register groups visible here:

- `regDCIO_UNIPHY5_*` and `regDCIO_UNIPHY6_*`: reserved UNIPHY macro control offsets, mostly sequential reserved slots.
- `regPWRSEQ0_*` / `regPWRSEQ1_*`: panel power sequencing, GPIO power-sequence control, backlight PWM, delay/ref-divider, and spare registers.
- `regDSCC{0,1,2}_*`, `regDSCCIF{0,1,2}_*`, `regDSC_TOP{0,1,2}_*`: Display Stream Compression controller, interface, top control, PPS config, error/status, rate-buffer, memory-power, and debug registers.
- `regDC_PERFMON19` through `regDC_PERFMON22`: display performance counter/control/status register sets.
- HPO-related blocks: `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL*`, HDMI stream encoder AFMT/DME/VPG blocks, DP stream encoders `0..3`, APG blocks, DME blocks, VPG blocks, DP SYM32 encoders, DP link encoders, and DP DPHY SYM32 blocks.
- `regDCHVM_*`: display HVM/RIOMMU-related control/status offsets.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: VGA sequencer/CRT/graphics/attribute indexed-register constants.
- `ixAZALIA_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZF0STREAM*`, `ixAZF0ENDPOINT*`, `ixAZF0INPUTENDPOINT*`: Azalia/HD-audio codec, stream, endpoint, sink-info, descriptor, CRC, and pin/control indexed-register constants.

Dependencies are implicit: downstream AMDGPU/DC display code will include this header and pass these macros into register access helpers that understand register address spaces and `_BASE_IDX` values. The visible constants distinguish direct register-style names prefixed `reg` from indexed-register names prefixed `ix`.

Integration role: this file is part of the ASIC register database for DCN 3.1.6. It provides the ABI-like hardware contract between driver source and display/audio hardware blocks. Correctness depends on exact numeric values, naming consistency, and matching companion mask/shift headers or generated register lists elsewhere.

Risks:

- Any typo in an offset or `_BASE_IDX` can route reads/writes to the wrong hardware register.
- Repeated patterned blocks, especially `DSCC`, `DP_SYM32_ENC`, `AZF0ENDPOINT`, and stream indices, are easy to edit incorrectly by hand.
- The chunk begins mid-definition context, so earlier include guards, file provenance, and preceding macro continuity are not visible.
- Some aliases intentionally share values, e.g. `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `_DATA` both map to `0x3776`; consumers must know whether this is expected.

Study notes: treat this as generated hardware metadata, not normal handwritten C. When tracing behavior, search for these symbols in AMD display code to find register programming paths. Compare same-index blocks side by side to understand per-instance offset spacing, but avoid assuming semantic behavior from names alone without the corresponding bitfield definitions.
