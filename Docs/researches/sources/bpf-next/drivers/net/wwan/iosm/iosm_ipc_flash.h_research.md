# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_flash.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_flash.h`
- Purpose: defines flash/EBL protocol constants, message formats, and public flashing entrypoints used by the IOSM bootstrap implementation.
- Important symbols: package IDs in `enum iosm_flash_package_type`, OOS action/type enums, EBL capability offsets in `enum iosm_ebl_rsp`, `struct iosm_flash_msg_control`, `struct iosm_flash_data`, `struct iosm_swid_table`.
- Dependencies/integration: paired tightly with `iosm_ipc_flash.c` and `iosm_ipc_devlink.h`; sizes and offsets here define the modem wire protocol and EBL response buffer interpretation.
- Risks/study notes: buffer sizes, timeout values, and magic numeric offsets are protocol-critical and mostly undocumented in code; any modem generation mismatch would surface here first, so compare these constants against firmware/ABI docs before changing behavior.
