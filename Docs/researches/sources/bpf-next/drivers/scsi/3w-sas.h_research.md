# Research: sources/bpf-next/drivers/scsi/3w-sas.h

Source group: `group-003166-8967c550fee1`
Grouped report: `Docs/researches/groups/group-003166-8967c550fee1_research.md`

## `sources/bpf-next/drivers/scsi/3w-sas.h`
- Purpose: controller ABI header for the SAS driver, defining Liberator register offsets, queue semantics, command/sense/event structs, ioctl payloads, and `TW_Device_Extension`.
- Important symbols/config: register offsets and masks (`TWL_HISTAT`, `TWL_HIMASK`, `TWL_HOBQPL`, `TWL_HOBQPH`, `TWL_DOORBELL_*`, `TWL_PULL_MODE`), queue/status helpers (`TW_RESID_OUT`, `TW_NOTMFA_OUT`), limits (`TW_Q_LENGTH`, `TW_MAX_SECTORS`, `TW_LIBERATOR_MAX_SGL_LENGTH`), firmware IDs (`TW_9750_ARCH_ID`, `TW_CURRENT_DRIVER_SRL`), and `TW_IOCTL_FIRMWARE_PASS_THROUGH`.
- Wire-format structures: `TW_SG_Entry_ISO`, `TW_Command`, `TW_Command_Apache`, `TW_Command_Apache_Header`, `TW_Command_Full`, `TW_Initconnect`, `TW_Event`, `TW_Ioctl_Buf_Apache`, `TW_Param_Apache`, `TW_Compatibility_Info`, and `TW_Device_Extension`. `#pragma pack(1)` makes these layouts ABI-critical.
- Integration role: this header encodes the SAS controller’s queue protocol, sense-buffer format, and DMA descriptor layout used throughout `3w-sas.c`.
- Risks: several register macros ignore their parameter and directly reference `tw_dev` (`TWL_MASK_INTERRUPTS`, `TWL_UNMASK_INTERRUPTS`, `TWL_CLEAR_DB_INTERRUPT`, `TWL_SOFT_RESET`), which is fragile macro hygiene and only works when callers happen to use that variable name; `TW_SG_Entry_ISO` stores `dma_addr_t` directly in packed command packets, so binary layout changes with architecture/compiler model instead of explicit fixed-width little-endian fields.
- Study notes: unlike `3w-9xxx.h`, this header models sense-buffer reposting explicitly via `TW_Command_Apache_Header` and separate `sense_buffer_*` arrays in `TW_Device_Extension`; outbound queue entries can represent either request IDs or MFAs, which is why `TW_NOTMFA_OUT()` matters.
