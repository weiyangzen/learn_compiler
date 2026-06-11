# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_bank_state.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_bank_state.h`
State container for saved bank CSR contents. It defines per-ring snapshots and the full `struct adf_bank_state` layout consumed by save/restore helpers. ABI relevance is high if this state is persisted or shared with migration logic; fields like `reserved*` imply layout stability concerns.
