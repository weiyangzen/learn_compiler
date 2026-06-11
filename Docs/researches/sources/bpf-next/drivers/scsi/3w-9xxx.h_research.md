# Research: sources/bpf-next/drivers/scsi/3w-9xxx.h

Source group: `group-003166-8967c550fee1`
Grouped report: `Docs/researches/groups/group-003166-8967c550fee1_research.md`

## `sources/bpf-next/drivers/scsi/3w-9xxx.h`
- Purpose: hardware/firmware ABI header for the 9000-series driver, defining register bits, queue formats, command packet layouts, event/error tables, ioctl payloads, and the per-adapter state struct `TW_Device_Extension`.
- Important symbols/config: AEN/error string tables (`twa_aen_table`, `twa_error_table`, `twa_aen_severity_table`); register/control/status bit defines; firmware compatibility constants (`TW_CURRENT_DRIVER_SRL`, `TW_BASE_FW_*`, `TW_FW_SRL_LUNS_SUPPORTED`); queue sizes (`TW_Q_LENGTH`, `TW_MAX_RESPONSE_DRAIN`, `TW_MAX_AEN_DRAIN`); ioctl codes and error returns (`TW_IOCTL_*`).
- Wire-format structures: `TW_SG_Entry`, `TW_Command`, `TW_Command_Apache`, `TW_Command_Apache_Header`, `TW_Command_Full`, `TW_Initconnect`, `TW_Event`, `TW_Ioctl_Buf_Apache`, `TW_Param_Apache`, and `TW_Compatibility_Info`. These are the binary contract between driver and controller/userspace tooling.
- ABI-sensitive helpers: `TW_OPRES_IN`, `TW_OPSGL_IN`, `TW_RESID_OUT`, `TW_REQ_LUN_IN`, `TW_CPU_TO_SGL`, and register-address macros encode firmware-visible fields without C bitfields. `TW_CPU_TO_SGL` switches between `__le32` and `__le64` based on `CONFIG_ARCH_DMA_ADDR_T_64BIT`.
- Integration role: this header is the shared schema for MMIO access, DMA descriptor construction, AEN decoding, ioctl payload interpretation, and per-device driver bookkeeping.
- Risks: compile-time `dma_addr_t` width changes packet layout and SGL capacity (`TW_APACHE_MAX_SGL_LENGTH`, `TW_COMMAND_SIZE`), so ABI reasoning must always consider target architecture; tables are mutable globals in a header rather than `const`; many semantics are macro-driven, so incorrect endian or packing assumptions would break firmware communication.
- Study notes: the main conceptual split is between `oldcommand` and `newcommand` packet formats inside `TW_Command_Full`; `TW_Device_Extension` shows every moving part the `.c` file manages, including free/pending queues, event queue, ioctl state, and compatibility info.
