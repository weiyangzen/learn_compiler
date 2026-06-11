# Research: sources/bpf-next/include/linux/remoteproc/pruss.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/remoteproc/pruss.h`
Purpose: TI PRU-ICSS user-facing interfaces layered on top of remoteproc. Important symbols are `enum pruss_pru_id`, `enum pru_ctable_idx`, `PRU_RPROC_DRVNAME`, conditional APIs `pru_rproc_get()`, `pru_rproc_put()`, `pru_rproc_set_ctable()`, and `is_pru_rproc()`. Integration role is to let other drivers locate PRU remoteprocs and program constant-table mappings when `CONFIG_PRU_REMOTEPROC` is enabled, with `-EOPNOTSUPP` stubs otherwise. Risk: behavior is compile-time feature gated, so consumers must handle stubbed failure paths correctly.
