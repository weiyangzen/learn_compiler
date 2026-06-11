# Research: sources/bpf-next/drivers/firmware/efi/stmm/tee_stmm_efi.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/efi/stmm/tee_stmm_efi.c`
Purpose: EFI variable backend that replaces generic efivars ops with a TEE-backed implementation speaking the `mm_communication.h` protocol. Important symbols are global `tee_efivars`, `max_buffer_size`/`max_payload_size`, `tee_mm_communicate()`, `mm_communicate()`, `setup_mm_hdr()`, the EFI variable op callbacks, and probe/remove hooks for the `tee_client_driver`. Dependencies: Linux TEE client APIs, efivars registration, UCS-2 helpers, and the StandaloneMM protocol constants. Integration role: on probe it opens an OP-TEE context/session, queries max payload, unregisters generic efivars ops, and installs this backend for variable get/set/enumeration/query. Risks/study notes: one global `pvt_data` and global size limits imply a singleton design; payload sizing is defensive but subtle; `get_property_int()` converts `EFI_NOT_FOUND` to success for non-RO variables; `tee_set_variable_nonblocking()` is stubbed as `EFI_UNSUPPORTED`.
