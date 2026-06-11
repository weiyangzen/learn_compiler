# Research: sources/bpf-next/drivers/crypto/hisilicon/qm_common.h

Source group: `group-001235-950dd80d8d7a`
Grouped report: `Docs/researches/groups/group-001235-950dd80d8d7a_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/qm_common.h`
- Purpose: shared QM hardware descriptor definitions used by the generic QM driver and accelerator-specific code.
- Important symbols: `struct qm_cqe`, `qm_eqe`, `qm_aeqe`, `qm_sqc`, `qm_cqc`, `qm_eqc`, `qm_aeqc` mirror device-visible layouts with little-endian fields; function declarations expose shared helpers `qm_set_and_get_xqc()`, `hisi_qm_show_last_dfx_regs()`, and `hisi_qm_set_algqos_init()`.
- Dependencies/integration: included by `qm.c` and likely device-specific drivers that need to fill/read QM queue context records.
- Risks: these structs are hardware ABI. Field order, width, and endianness must stay exact; any padding/alignment drift would break mailbox/XQC transactions. `QM_DBG_READ_LEN` is also defined in `qm.c`, so duplication can drift.
- Study notes: use this header as the reference for queue-context binary layouts while reading mailbox/XQC programming in `qm.c`.
