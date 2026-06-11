# Research: sources/bpf-next/include/linux/firmware/broadcom/tee_bnxt_fw.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/broadcom/tee_bnxt_fw.h`
- Purpose: Broadcom BNXT TEE firmware service hooks.
- Important symbols: `tee_bnxt_fw_load()` and `tee_bnxt_copy_coredump()`.
- Dependencies/integration: minimal interface likely consumed by BNXT firmware/diagnostic code to load firmware via trusted execution and extract coredump data.
- Risks/study notes: no config stubs or structure definitions here, so callers require the implementation to be linked. Buffer/offset semantics for coredump copy are ABI-significant but not defined in this header.
