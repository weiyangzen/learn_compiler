# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-jpeg.h

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-jpeg.h`
- Purpose: static JPEG bitstream templates used to synthesize MJPEG frames from hardware payloads.
- Important symbols/config:
  - `jpeg_header[]` is the baseline header blob.
  - `SOF0_START` marks the SOF0 segment offset used for width/height patching.
  - `DQT_START`, `DQT_LEN`, and `jpeg_dqt[4][DQT_LEN]` provide four quantization table presets.
- Dependencies/integration:
  - `solo_update_mode()` in the encoder path patches geometry and swaps in a quantization table chosen by `solo_g_jpeg_qp()`.
- Risks:
  - Offsets are hard-coded byte positions; any header layout change would silently break size or quantization patching.
- Study notes:
  - This header is effectively part of the driver’s userspace-visible bitstream ABI for MJPEG capture.
