# Research: sources/bpf-next/drivers/firmware/efi/stmm/mm_communication.h

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/efi/stmm/mm_communication.h`
Purpose: wire-format header for EFI variable operations tunneled to StandaloneMM running behind OP-TEE. Key symbols are `PTA_STMM_UUID`, `EFI_MM_VARIABLE_GUID`, the `SMM_VARIABLE_FUNCTION_*` opcode set, and packed transport structs such as `efi_mm_communicate_header`, `smm_variable_communicate_header`, `smm_variable_access`, `smm_variable_getnext`, and property/query payloads. Dependencies are Linux EFI types plus OP-TEE/UUID conventions; integration role is ABI definition shared by the TEE client implementation. Risks/study notes: flexible-array payload layouts and `size_t` fields make exact size calculations architecture-sensitive, and comments note an EDK2 boundary bug that callers compensate for elsewhere.
