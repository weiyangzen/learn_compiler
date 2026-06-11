# Research: sources/bpf-next/drivers/input/touchscreen/sur40.c

Source group: `group-002036-39df35ddf501`
Grouped report: `Docs/researches/groups/group-002036-39df35ddf501_research.md`

## `sources/bpf-next/drivers/input/touchscreen/sur40.c`
- Purpose: combined USB multitouch + V4L2 video driver for Microsoft/Samsung SUR40 PixelSense, exposing contact blobs as input and the IR image stream as video capture.
- Key symbols/config: `sur40_poll()` bulk-reads blob packets from endpoint `0x86`; `sur40_process_video()` reads image headers from `0x82` and DMA-scatters full frames into vb2 buffers; V4L2 controls map to vendor USB poke commands for brightness/contrast/gain/backlight preprocessing.
- Dependencies/integration: USB bulk/control transfers, input polling, MT slots, V4L2 device/video node, vb2 DMA-SG queueing, module parameters for initial controls.
- Risks/study notes: protocol is reverse-engineered and command comments explicitly warn about EEPROM corruption risk from wrong USB recipient types; one polled path services both touch and video, so timing/throughput interactions matter; packet/frame integrity checks are minimal but present.
