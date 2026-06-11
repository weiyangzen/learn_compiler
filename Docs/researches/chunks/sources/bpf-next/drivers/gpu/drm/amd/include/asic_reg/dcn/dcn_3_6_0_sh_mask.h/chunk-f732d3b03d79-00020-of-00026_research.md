## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.6 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible region covers display compression, HPO, HDMI, metadata/audio packet, video packet generator, and performance monitor blocks.

Important symbol groups:

- `DSCC1_*`, `DSCC2_*`, `DSCC3_*`: DSC compressor control/status fields. Visible registers include `DSCC_CONFIG0/1`, `DSCC_STATUS`, interrupt status/enables, `DSCC_PPS_CONFIG0` through `DSCC_PPS_CONFIG22`, memory power controls, squared/max error counters, rate buffer fullness levels, and debug bus rotation.
- `DSCCIF1_*`, `DSCCIF2_*`, `DSCCIF3_*`: DSC input interface configuration, including underflow recovery/status, input pixel format, bits per component, picture width/height, and double-buffer pending state.
- `DSC_TOP1_*`, `DSC_TOP2_*`, `DSC_TOP3_*`: top-level DSC clock/debug controls such as `DSC_CLOCK_EN`, gate-disable fields, dynamic clock gating, and debug clock mux selection.
- `DC_PERFMON20_*` through `DC_PERFMON23_*`: display performance monitor register fields for event selection, counter state, run/stop controls, interrupt status/ack bits, high/low values, and counter read selectors.
- `HPO_TOP_*` and `DP_STREAM_MAPPER_CONTROL*`: high-performance output clock/hardware enable controls and mapping of DP streams to link targets.
- HDMI/HPO families: `HDMI_LINK_ENC_*`, `HDMI_FRL_ENC_*`, `HDMI_STREAM_ENC_*`, `HDMI_TB_ENC_*` define HDMI link enable/reset, FRL lane/training/jitter/memory controls, stream encoder clocks/FIFO state, transport block packet controls, ACR values, generic packet scheduling, DB pending bits, CRC setup, and timing fields.
- Audio/metadata packet blocks: `AFMT5_*`, `DME5_*`, `VPG5_*` define audio infoframe/channel-status fields, CRC/ramp/test controls, metadata engine controls, generic packet storage/update state, ISRC/MPEG info, and memory power controls.

The dependency surface is purely preprocessor-level: consumers include this header to compose or extract 32-bit MMIO register values using matching `__SHIFT` and `_MASK` constants. The visible chunk has no functions, types, includes, or guards; those may exist outside this chunk. The `addressBlock:` comments are important because they group macros by hardware block and instance, and likely align with a separate register-address header.

Integration role: this file is ABI-relevant hardware description for the AMDGPU display driver. Driver code can use these constants to program DSC PPS packets, clock-gating policy, interrupt enables/acks, HDMI packet emission, perf counters, and memory power states without hardcoding bit positions at call sites.

Risks:

- Values are hardware-contract constants; a wrong shift or mask silently programs the wrong bitfield.
- Many blocks are repeated by instance number with near-identical layouts, so copy/generation drift between `DSCC1`, `DSCC2`, and `DSCC3` would be hard to spot manually.
- Several masks use high bits such as `0x80000000L` and full-register masks like `0xFFFFFFFFL`; consumers must use appropriate unsigned-width handling.
- The chunk starts and ends mid-file, including a truncated final macro line for `HDMI_TB_ENC_CRC_CNTL`, so completeness cannot be assessed from this view.

Study notes: read each register as paired `FIELD__SHIFT` plus `FIELD_MASK`; field width is implied by the mask. Status/ack/control fields often share a register, especially interrupt and packet-update controls. DSC PPS config fields mirror Display Stream Compression parameters: image size, slice size, BPP/BPC, RC buffer thresholds, QP ranges, and BPG offsets. The HPO/HDMI region is more about link bring-up, packet scheduling, audio metadata, and FIFO/clock behavior than pixel processing itself.
