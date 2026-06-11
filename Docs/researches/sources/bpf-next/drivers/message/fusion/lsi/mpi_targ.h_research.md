# Research: sources/bpf-next/drivers/message/fusion/lsi/mpi_targ.h

Source group: `group-002280-82b6118864cc`
Grouped report: `Docs/researches/groups/group-002280-82b6118864cc_research.md`

## `sources/bpf-next/drivers/message/fusion/lsi/mpi_targ.h`
- Purpose: target-mode ABI for posting command buffers, receiving target commands, moving data/status, and aborting target-side I/O across SPI/FCP/SSP transports.
- Important symbols: command buffer descriptors and post requests, protocol-specific command/status buffer structs (`MPI_TARGET_FCP_CMD_BUFFER`, `MPI_TARGET_SCSI_SPI_CMD_BUFFER`, `MPI_TARGET_SSP_CMD_BUFFER`, `MPI_TARGET_*_RSP_*`), `MSG_TARGET_ASSIST_REQUEST`, `MSG_TARGET_ASSIST_EXT_REQUEST`, `MSG_TARGET_STATUS_SEND_REQUEST`, `MSG_TARGET_MODE_ABORT[_REPLY]`, plus context-word encode/decode macros.
- Dependencies: common scalar types and `SGE_SIMPLE_UNION`/`SGE_IO_UNION`; relies heavily on `ReplyWord`/context values defined by firmware. Endianness notes are embedded for FCP/SPI/SSP response payload layouts.
- Integration role: this is the target-mode half of the MPI stack, complementing initiator/IOC control headers. It defines how firmware-owned command slots are posted and later referenced by queue tags, I/O indexes, and reply words.
- Risks: several structures are protocol-wire overlays with endian caveats; using native integer interpretation blindly is unsafe. There are obsolete MPI v1.0/v1.2 compatibility macros and parallel “base/list” posting paths, increasing maintenance complexity.
- Study notes: understand the lifecycle: post command buffers -> receive command via reply/context -> assist data transfer/status -> optionally repost or abort. The context packing macros are important because target mode identifies work through packed integers rather than richer structs.
