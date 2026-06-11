# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_capture.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_capture.c`
Implements the capture video node: supported output formats, size/stride programming into the load table, queue/state machine for pending/current/complete buffers, vb2 ops, video-device ioctls/fops, and immutable media link from ISP processor to capture. Integration-wise it consumes processor dimensions and load-buffer sync events to push completed frames out with timestamps/sequence numbers. Risks are the custom three-slot buffer state machine, alignment assumptions for stride/address math, and hard validation that capture and processor dimensions match because no crop/scale path exists here.
