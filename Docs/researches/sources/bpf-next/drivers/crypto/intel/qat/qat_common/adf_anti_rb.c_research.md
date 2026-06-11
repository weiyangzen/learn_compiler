# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_anti_rb.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_anti_rb.c`
Anti-rollback runtime checks. It wraps admin SVN query/commit helpers and implements `adf_anti_rb_check()` by reading a device CSR, decoding status with `FIELD_GET(ADF_SVN_STS_MASK, ...)`, and handling pass/fail/retry/timeout semantics with a retry counter stored in `anti_rb_data`. Dependencies are devmgr lookup, admin SVN commands, anti-rollback hardware callbacks/offsets, and CSR access. Integration role is currently gen6-oriented secure-version enforcement. Risk note: retry state is mutable per device and only reset on PASS or timeout exhaustion.
