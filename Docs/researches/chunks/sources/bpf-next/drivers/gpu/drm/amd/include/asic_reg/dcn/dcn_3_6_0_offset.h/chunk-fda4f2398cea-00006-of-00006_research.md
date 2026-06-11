## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`

This chunk is the tail of an AMD DCN 3.6 register-offset header. It contains only preprocessor constants mapping hardware register names to numeric offsets, plus paired `*_BASE_IDX` constants for MMIO register-base selection. There are no functions, structs, control flow, or include dependencies visible in this chunk.

Important symbol groups visible:

- `regDSCC2_*`, `regDSCC3_*`: DSC compressor/controller registers for DSC instances 2 and 3, including PPS config registers, status, interrupt control, memory power control, error counters, rate-buffer fullness, and debug bus rotation.
- `regDSCCIF2_*`, `regDSCCIF3_*`, `regDSC_TOP2_*`, `regDSC_TOP3_*`: DSC interface and top-level DSC control/debug registers.
- `regDC_PERFMON21_*` through `regDC_PERFMON23_*`: display perfmon counter/control/value registers associated with DSC/HPO blocks.
- `regHPO_*`, `regDP_STREAM_MAPPER_*`: high-performance output top-level and stream-mapper controls.
- `regHDMI_*`, `regAFMT5_*`, `regDME5_*`, `regVPG5_*`: HPO HDMI link, FRL, stream encoder, audio format, data-metadata, video packet generator, and transport block registers.
- `regDP_STREAM_ENC[0-3]_*`, `regAPG[0-3]_*`, `regDME[6-9]_*`, `regVPG[6-9]_*`, `regDP_SYM32_ENC[0-3]_*`: four repeated DisplayPort stream encoder pipelines with audio packet generation, metadata packet generation, symbol encoder, CRC, MSA, SDP, panel replay, symbol counting, and memory power controls.
- `regDP_LINK_ENC[0-1]_*`, `regDP_DPHY_SYM32[0-1]_*`: DP link encoder and DP PHY symbol32 control/status/test-pattern/CRC/SAT/VC-rate registers.
- `regDCHVM_*`, `regDLPC_*`: display virtualization/memory and low-power controller registers.
- `regDPIA_*`: DPIA microcontroller/glue/performance/interrupt/status registers for ports 0-3.
- `ixAZALIA_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZF0STREAM*`, `ixAZF0ENDPOINT*`, `ixAZF0INPUTENDPOINT*`: indexed Azalia/HD-audio codec, stream, endpoint, sink-info, descriptor, CRC, and input-endpoint register indices.

Integration role: this header is a low-level ABI between the AMDGPU display driver and DCN 3.6 hardware register maps. Driver code can use these macros with register-access helpers to read/write display, HDMI/DP, audio, DSC, perfmon, DPIA, and power-control registers without hardcoding numeric offsets at each callsite.

Configuration pattern:

- `reg...` macros map MMIO-style register names to offsets such as `0x30bd`, `0x3623`, or `0x13800`.
- Each `reg...` symbol generally has a companion `reg..._BASE_IDX`, commonly `2` or `3` in this chunk.
- `ix...` macros map indexed-register spaces and do not show paired `BASE_IDX` constants here.
- Address-block comments provide hardware block names and base addresses, but the macro values are already flattened offsets/indices used by the driver.

Risks:

- These constants are hardware-contract data; an incorrect value can silently target the wrong register and cause display/audio failures, hangs, bad power behavior, or invalid diagnostics.
- The repeated endpoint/stream blocks are highly copy-paste-like. Small numbering mistakes across `ENC0`-`ENC3`, `ENDPOINT0`-`ENDPOINT7`, or `STREAM0`-`STREAM15` would be hard to detect by inspection.
- The chunk begins mid-file and mid-DSCC2 sequence, so surrounding include guards, generated-file metadata, and earlier register groups are not visible here.
- `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `_DATA` both map to `0x3776`, which may be intentional aliasing, but consumers must treat aliases carefully.

Study notes:

- Read this file as generated register-map data, not as algorithmic code.
- The naming convention encodes block, instance, and register purpose: e.g. `regDP_SYM32_ENC2_*` is DP symbol encoder instance 2; `ixAZF0ENDPOINT4_*` is indexed Azalia function-0 endpoint 4.
- For behavior, pair this offset header with corresponding mask/shift headers and the driver code that invokes register read/write macros.
- When auditing changes, compare repeated instance blocks mechanically rather than manually; most meaningful differences should be instance number, base address, offset range, or suffix.
