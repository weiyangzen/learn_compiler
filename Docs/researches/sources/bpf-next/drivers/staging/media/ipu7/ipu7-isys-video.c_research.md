# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-video.c

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-video.c`
- Purpose: V4L2 video-node implementation for ISYS capture outputs, including pixelformat table, ioctl handlers, stream setup/teardown with firmware, and stream-object lifetime management.
- Important symbols: `ipu7_isys_pfmts[]` maps V4L2 pixel formats to mbus codes and firmware frame formats; `ipu7_isys_setup_video()` resolves media topology and remote frame descriptors; `start_stream_firmware()`/`stop_streaming_firmware()`/`close_streaming_firmware()` manage firmware commands and completions.
- Dependencies: V4L2/video/vb2/media-controller stack, ISYS firmware ABI, CSI-2 helpers, queue helpers, power/runtime hooks, and media pipeline helpers.
- Integration role: exposes `/dev/video*` capture nodes and converts a graph-connected CSI2+sensor stream into firmware pin/input-pin configuration.
- Risks: defaulting to `stream 0` is pervasive in several paths; error handling during stream enable after firmware start only stops streaming firmware, not obviously closing it in all cases; format negotiation assumes exact width/height/code match with upstream subdev.
- Study notes: `sizeimage` intentionally includes DMA overshoot padding; `ipu7_isys_fw_pin_cfg()` is the key ABI encoder for `ipu7_insys_stream_cfg`, especially `dt`, unpacking behavior, output pin linkage, and stride.
