# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_gbl.h

Source group: `group-003259-a3ba0a3fd46c`
Grouped report: `Docs/researches/groups/group-003259-a3ba0a3fd46c_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_gbl.h`
- Purpose: umbrella prototype/header exporting cross-file APIs, globals, and selected feature hooks for the qla2xxx driver.
- Important symbols:
  - Declares debugfs entrypoints: `qla2x00_dfs_setup/remove`, `qla2x00_dfs_create_rport/remove_rport`.
  - Declares EDIF APIs: `qla_edif_*`, `qla24xx_sadb_update`, `qla24xx_issue_sa_replace_iocb`, `qla28xx_start_scsi_edif`, `qla24xx_sa_update_iocb`, `qla24xx_auth_els`, `qla28xx_sa_update_iocb_entry`.
  - Exposes many core services consumed by the visible files: work posting, mailbox waits, firmware tracing, qpair/SRB/IOCBC allocation, session deletion, async discovery, PUREX copying, and buffer-pool/resource helpers.
  - Global tunables relevant here include `ql2xsecenable`, `ql2xenforce_iocb_limit`, `ql2xnvmeenable`, `ql2xmqsupport`, and others.
- Dependencies/configuration:
  - Includes only `<linux/interrupt.h>` directly; function signatures rely on many driver-private types from other headers.
- Integration role:
  - Defines the coupling surface between implementation units. The visible `.c` files rely on this header to call into the rest of the driver stack.
- Risks:
  - Prototype density is high; stale or mismatched declarations would be costly because many subsystems cross-call through this file.
  - Feature scope is broad, so header churn here likely has wide rebuild impact.
- Study notes:
  - This file is best used as an index: when reading `qla_dfs.c` or `qla_edif.c`, check here to see which helpers are external versus locally implemented.
