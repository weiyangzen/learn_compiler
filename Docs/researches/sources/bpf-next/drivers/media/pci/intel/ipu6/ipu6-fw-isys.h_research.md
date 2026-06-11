# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-isys.h

Source group: `group-002165-9b6a803e8adc`
Grouped report: `Docs/researches/groups/group-002165-9b6a803e8adc_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6-fw-isys.h`
- Purpose: declares the ISYS firmware ABI, queue layout, limits, and command/response enums.
- Important symbols: stream-count and queue-count constants (`IPU6_STREAM_ID_MAX`, `IPU6_BASE_*_QUEUES`); enums for send/response types, stream sources, virtual channels, frame formats, pin types, store/capture/sensor modes, and firmware errors; ABI structs such as `ipu6_fw_isys_stream_cfg_data_abi`, `ipu6_fw_isys_frame_buff_set_abi`, and response/proxy tokens.
- Dependencies: shared with FW-comms client code and likely other ISYS runtime code not shown here.
- Integration role: defines the exact host↔firmware message payloads and queue semantics for ISYS streaming.
- Risks: ABI must match firmware exactly; many u8-packed control fields encode policy that higher layers must set correctly; stream ID and queue maximums differ between IPU6 and IPU6SE.
- Study notes: this header is the main reference for interpreting FW commands/responses logged by `ipu6-fw-isys.c`.
