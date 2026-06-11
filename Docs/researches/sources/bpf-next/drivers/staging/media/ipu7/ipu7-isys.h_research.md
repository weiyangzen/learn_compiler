# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys.h

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys.h`
- Purpose: subsystem-level declarations for ISYS core state and firmware message buffers.
- Important symbols: `struct ipu7_isys` owns media/v4l2 devices, bus device, stream table/refcounts, PM/QoS state, message-buffer pools, async notifier, and CSI-2 array; `struct isys_fw_msgs` wraps either a frame buffset or stream config plus DMA/list metadata.
- Configuration: `IPU_ISYS_MAX_STREAMS` is 16; queue-size constants define FW syscom sizing assumptions; image bounds are `2..8160` x `2..8190`.
- Integration role: shared anchor for nearly every other ISYS source file.
- Risks: the comments mention fields like `syscom` and `isr_bits` that are not present here, suggesting comment drift; `streams_ref_count[]` correctness is critical because stream lookup returns borrowed references.
- Study notes: `ipu7_isys_csi2_config` and `sensor_async_sd` are the glue between fwnode-discovered sensors and CSI-2 ports.
