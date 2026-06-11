## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header. It defines `*_SHIFT` and `*_MASK` macros for display I/O hardware registers, used by DRM/AMDGPU display code to pack, extract, and update MMIO register fields without hard-coded bit arithmetic at call sites.

Important visible register groups:

- `DIG3_TMDS_CTL2_3_GEN_CNTL` and `DIG3_DIG_VERSION`: TMDS/DIG control fields for DIG3, including data selection, delay, inversion, modulation, feedback path, sync continuation, pattern output, and DIG type.
- `AFMT0` through `AFMT3`: repeated HDMI/DP audio formatter definitions. These cover ACP packets, VBI/audio packet control, audio infoframes, IEC 60958 channel status, CRC generation/result, ramp test controls, status, audio source selection, DTO debug controls, and AFMT memory power state.
- `DME0` through `DME3`: metadata engine control and memory power fields. Key fields include metadata enable, stream type, double-buffer pending/taken state, clear bits, disable, missed-transmission status, and memory power force/disable/state.
- `VPG0` through `VPG3`: video packet generator fields for generic packet access/data, frame and immediate update controls for generic packets `0..14`, status/conflict handling, memory power, ISRC packet data access, and MPEG infoframe payload/update fields.
- `DC_I2C_*`: display I2C/DDC control, arbitration, interrupt, software status, per-DDC hardware status, per-DDC speed/setup, transaction descriptors, data FIFO/indexing, EDID detect, and read-request interrupt fields. DDC ports `1..6` plus `DDCVGA` are represented.
- `DIO_*`: display I/O misc control/status, scratch registers, DP ALPM wakeup interrupt status for DIGA..DIGG, memory power status/control for I2C and DP links, clock gating controls, reset/status, HDMI RX status timer, PSP interrupt fields, and global DIO enable/status.
- `DIG0` through `DIG6_STREAM_MAPPER_CONTROL`: maps DIG streams to link targets via `DIG_STREAM_LINK_TARGET`.
- `DCIO_*` and `UNIPHYA_*`: generic DCIO controls, clock/reference selection, UNIPHY lane inversion, lane crossbar source selection, and PHY channel enable fields.

Dependencies are purely preprocessor-level: consumers must combine these macros with register-address macros and register access helpers from nearby AMDGPU/DCN headers. The visible chunk contains no functions, structs, includes, or compile-time guards; it is data-definition surface for other C code.

Integration role is hardware ABI binding. The macro names encode register block, instance, register, and field, allowing shared display code to write instance-specific fields while preserving exact ASIC bit layouts. Repeated `AFMT`, `DME`, and `VPG` patterns indicate per-DIG instances with identical field layouts.

Risks:

- Any incorrect mask or shift silently programs the wrong hardware bits, which can break display audio, infoframes, DDC/EDID reads, link routing, clock/power behavior, or interrupt handling.
- Many fields are write-one-to-clear or acknowledge-style by name, such as `*_CLR`, `*_ACK`, and missed/overflow status bits; misuse can lose hardware events.
- Repeated instance blocks invite copy/paste errors, especially where instance number changes but field layout remains identical.
- The chunk begins and ends mid-file, so header guards, address definitions, generation provenance, and later `UNIPHYA_CHANNEL_XBAR_CNTL` completion are not visible here.

Study notes:

- Treat this file as register schema, not logic.
- Read macro names left to right: block/instance, register, field, then whether it is a `SHIFT` or `MASK`.
- For modifying code that uses this header, verify both mask and shift against the target ASIC spec and the matching register address header.
- Pay special attention to DDC/I2C transaction fields, because status, interrupt, request, ACK, NACK, timeout, and data-index fields are split across several registers.
