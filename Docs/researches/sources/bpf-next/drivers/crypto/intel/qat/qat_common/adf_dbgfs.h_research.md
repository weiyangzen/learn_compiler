# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dbgfs.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dbgfs.h`
Conditional debugfs API wrapper. Exposes real hooks under `CONFIG_DEBUG_FS` and no-op stubs otherwise. Integration significance is that callers can invoke debugfs lifecycle helpers unconditionally.
