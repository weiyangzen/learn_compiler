## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is the beginning of an AMD DCN 3.5.0 ASIC register shift/mask header. It contains no executable code, only preprocessor constants defining bit positions and bit masks for MMIO register fields. The visible portion is focused on Azalia / HD-audio controller, stream, endpoint, codec converter, and codec pin-control register fields.

Important symbols are systematically named as:

- `REGISTER__FIELD__SHIFT`: bit offset for a register field.
- `REGISTER__FIELD_MASK`: mask for extracting or setting that field.

The header guard is `_dcn_3_5_0_SH_MASK_HEADER`. Constants use hexadecimal integer literals, mostly with an `L` suffix, implying intended use in C register access macros that combine masks and shifts.

Major visible register groups:

- `AZCONTROLLER0_*`: CORB/RIRB command and response ring control, immediate command/response interfaces, DMA position buffer base addresses, interrupt/status fields.
- `AZALIA_F2_CODEC_PIN_CONTROL_*` and `SINK_DESCRIPTION*`: sink metadata fields such as manufacturer ID, product ID, port IDs, and byte-wise sink description.
- `AZALIA_INPUT_CRC*` and `AZALIA_CRC*`: per-channel CRC fields for channels 0-7 across CRC banks.
- `AZF0STREAM0` through `AZF0STREAM15`: repeated stream FIFO sizing and latency counter fields, including min/max FIFO size, max latency support, reset, worst-case latency, cumulative latency, and request count.
- `AZF0ENDPOINT0` through visible parts of `AZF0ENDPOINT3`: repeated endpoint codec converter and pin-control definitions. These include audio widget capabilities, converter format, stream/channel ID, digital converter status/control, stream formats, supported size/rates, stripe control, GTC embedding/counter deltas, pin capabilities, unsolicited response, pin sense, widget output enable, speaker/channel allocation, audio descriptors, multichannel enable/mode, IEC 60958 channel-status override fields, LPIB snapshots, coding type, format-change status, remote keepalive, and audio enable/disable/format-change interrupt status.

Dependencies are implicit rather than included here: consumers need matching register address definitions, likely from adjacent generated ASIC register headers. This file provides field-level ABI for driver code that reads, writes, or updates DCN 3.5.0 hardware registers. It is not useful alone without the register offsets and access helpers.

Integration role: this is low-level hardware interface data for the AMDGPU DRM display/audio path. Driver code can use these masks and shifts to build values for MMIO writes or decode MMIO reads without hard-coding bit positions inline. The repeated endpoint/stream blocks suggest generated hardware-description output for multiple audio streams and display/audio endpoints.

Risks:

- Bit definitions are hardware ABI: incorrect masks or shifts can silently misprogram GPU audio/display hardware.
- Many blocks are mechanically repeated with endpoint or stream indices; copy/paste or generator errors would be hard to notice by inspection.
- Several fields occupy high bits, e.g. `AUDIO_ENABLED_MASK` at `0x80000000L`; signedness assumptions in consumers could matter if values are stored in signed types.
- The chunk is partial and ends mid-symbol at `AZF0ENDPOINT3_AZALIA_F0_PI...`, so endpoint 3 and later definitions cannot be assessed fully from this view.

Study notes:

- Treat this as generated register metadata, not hand-authored logic.
- When reading consumers, look for helper macros that combine `*_MASK` and `*_SHIFT`, and verify they preserve width and unsigned semantics.
- Compare endpoint blocks structurally when debugging audio endpoint behavior; endpoint 0, 1, and 2 appear intentionally parallel in the visible chunk.
- For hardware bring-up or regression review, prioritize fields controlling DMA/ring enable, unsolicited responses, hot-plug audio enable, format change interrupts, and multichannel routing.
