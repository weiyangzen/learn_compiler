# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_mstate_mgr.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_mstate_mgr.h`
Purpose/role: public migration-state IDs, manager/preamble/register-info structs, and callback typedefs. Important symbols: fixed 8-byte ID constants like `ADF_MSTATE_ETRB_IDS`, `ADF_MSTATE_GEN_IDS`, and the APIs for preamble/section add, lookup, and remote init.
Dependencies/integration: shared by users of the migration-state manager; the ID constants define the logical section namespace. Risks/study notes: IDs are hard ABI strings with `ADF_MSTATE_ID_LEN == 8`, so producers and consumers must match exactly.
