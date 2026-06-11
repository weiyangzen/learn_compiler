## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 register bitfield header. It defines `#define` constants for register field shifts and masks used by the AMDGPU display driver to pack, update, and read MMIO register fields safely.

Important symbol groups visible here:

- `MPCC_MCM3_*`: 1D LUT RAM region fields and MCM memory power controls for shaper, 3D LUT, and 1D LUT memory.
- `OTG0` through `OTG3`: timing-generator fields for vertical count stop, DLPC/resync snapshot state, long vblank status, CRC window readback, and DRR count tracking.
- `DP0` through `DP4`: DisplayPort stream/link controls, MSA transmission enable, MST encryption/status fields, ALPM scrambled-zero controls, and stream/link symbol counters.
- `DIG0` through `DIG4`: digital frontend/backend clock, enable, FIFO, HDMI control, Dolby Vision, TMDS encoding/color format, soft reset, and clock-gating fields.
- `AFMT0` through `AFMT5`: audio format ACP packet type/data fields and blank-test-data packet control.
- `DIO_*`, `DIO_DPIA_MUX*`, `DPIA_*`: display I/O status, clock gating, PSP interrupt status/clear, DPIA muxing, DPIA MU clocks/resets/status/interrupt/performance counters.
- `DSCC0` through `DSCC3`, `DSC_TOP0` through `DSC_TOP3`: DSC compressor configuration, interrupt status, debug, and dynamic clock-gating controls.
- `HDMI_*`: HDMI link encoder, FRL encoder, stream encoder FIFO, TMDS/FRL packetization, ACR, metadata packets, CRC, encryption, buffer/memory power, and timing fields.
- `DP_STREAM_ENC*`, `DP_SYM32_ENC*`, `DP_DPHY_SYM32*`: newer DP stream/symbol encoder fields, encryption status, SAT virtual-channel encryption fields, symbol/cycle counters, and cipher error status.
- `DLPC_*`: DLPC enable, trigger, snapshot, counter, and spare registers.
- `AZALIA_*`, `AZF0ENDPOINT*`: HDMI/DP audio codec ACP packet fields and endpoint fine-grain clock-gating controls.

Dependencies are implicit preprocessor consumers: this file supplies constants only, with no functions, types, includes, or runtime logic in the visible chunk. It is expected to be paired with register address headers and AMD display register helper macros that combine `*_MASK` and `*__SHIFT` values for read-modify-write operations.

Integration role: this is hardware ABI data for the DCN 3.5.1 display stack. Driver code depends on the exact spelling and numeric values of these macros to program display pipelines, link encoders, audio packets, DSC, HDMI FRL/TMDS, DP MST encryption, DPIA/USB-C-like display paths, GPIO/DDC, and power/clock gating.

Risks:

- Values are hardware-contract constants; hand edits can cause silent display breakage, bad link training, broken audio/HDCP/MST, or power-management regressions.
- Many repeated per-instance blocks differ only by instance number, so copy/paste or generator mistakes are hard to notice.
- Several masks occupy high bits, including `0x80000000L`; callers must use unsigned-safe register operations to avoid sign-related surprises on unusual build paths.
- The chunk begins and ends mid-file, including a truncated final `#define`, so completeness and header guard closure cannot be verified from this view.

Study notes: treat this file as generated register metadata, not algorithmic code. When researching behavior, follow macro usage sites in AMD DC display code rather than trying to infer semantics from masks alone. Pattern matching by block prefix (`DPn`, `DIGn`, `OTGn`, `DPIA_PORTn`) is the main way to map these constants to display pipeline instances.
