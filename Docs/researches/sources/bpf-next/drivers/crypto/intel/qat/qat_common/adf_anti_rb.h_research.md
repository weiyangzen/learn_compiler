# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_anti_rb.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_anti_rb.h`
Anti-rollback interface/header. Defines status constants, retry delay, query enum (`ARB_*_SVN`), `struct adf_anti_rb_hw_data`, and helper prototypes. It is used by admin, hw-data, and sysfs/security flows. Study note: `ADF_SVN_STS_MASK` consumes low 8 bits, so CSR layout assumptions live here.
