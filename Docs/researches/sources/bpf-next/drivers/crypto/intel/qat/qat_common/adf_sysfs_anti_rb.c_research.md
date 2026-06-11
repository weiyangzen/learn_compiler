# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_anti_rb.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_sysfs_anti_rb.c`
Purpose/role: exposes anti-rollback SVN state and commit control under `qat_svn/`. Important symbols: read-only attrs `enforced_min`, `active`, `permanent_min`, write-only `commit`, and `adf_sysfs_start_arb()/stop_arb()`.
Dependencies/integration: depends on anti-rollback query/commit hooks and only enables the group when hardware reports the feature active. Risks/study notes: `commit` accepts only a truthy boolean write and immediately performs the irreversible operation via `adf_anti_rb_commit()`.
