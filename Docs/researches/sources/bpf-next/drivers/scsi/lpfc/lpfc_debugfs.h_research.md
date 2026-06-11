# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_debugfs.h

Source group: `group-003223-284d1ea7e42c`
Grouped report: `Docs/researches/groups/group-003223-284d1ea7e42c_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_debugfs.h`
- Purpose: shared debugfs/iDiag definitions for `lpfc`, including buffer sizes, command opcodes/argument layouts, trace structs, and inline queue-dump helpers used outside debugfs proper.
- Important symbols/configuration:
  - Under `CONFIG_SCSI_LPFC_DEBUG_FS` it defines fixed buffer sizes such as `LPFC_NODELIST_SIZE`, `LPFC_NVMESTAT_SIZE`, `LPFC_SCSISTAT_SIZE`, `LPFC_EXT_ACC_BUF_SIZE`, and `LPFC_DEBUG_OUT_LINE_SZ`.
  - `iDiag` protocol constants:
    - command opcodes in `struct lpfc_idiag_cmd` (`PCICFG_*`, `BARACC_*`, `QUEACC_*`, `DRBACC_*`, `CTLACC_*`, `MBXACC_*`, `EXTACC_RD`);
    - argument-count and field-index macros like `IDIAG_PCICFG_WHERE_INDX`, `IDIAG_BARACC_*`, `IDIAG_QUEACC_*`.
  - Debug structs: `lpfc_debug`, `lpfc_debugfs_trc`, `lpfc_debugfs_nvmeio_trc`, `lpfc_idiag_offset`, `lpfc_idiag`, `lpfc_rx_monitor_debug`.
  - Discovery trace masks: `LPFC_DISC_TRC_*`.
  - `lpfc_nvmeio_data` macro routes callsites into `lpfc_debugfs_nvme_trc` when enabled, or `no_printk` when disabled.
- Dependencies:
  - Assumes internal queue/HBA types and helpers exist, especially `struct lpfc_queue`, `lpfc_sli4_qe`, `LPFC_LBUF_SZ`, `LPFC_MAX_RXMONITOR_ENTRY`, and `phba->sli4_hba.*`.
  - Uses kernel logging APIs (`printk`, `pr_err`, `dev_printk`) in inline dump helpers.
- Integration role:
  - This header is effectively the ABI for the debugfs command parser in `lpfc_debugfs.c`: userspace writes numeric opcode/argument tuples whose structure is encoded here.
  - The inline dump helpers provide a second diagnostic path for queue dumps that other driver code can call directly, independent of debugfs file creation.
- Risks:
  - The opcode/argument maps and fixed buffer sizes are user-visible behavior; changes here alter debugfs semantics.
  - Large numbers of inline helpers/logging paths mean including this header pulls in heavy debug behavior and queue assumptions.
  - When debugfs is disabled, only a small macro fallback remains; there are no full no-op declarations for most debugfs entry points in this header.
- Study notes:
  - Treat this as the key legend for parsing `lpfc_debugfs.c`.
  - The `enum` at file end (`writeGuard`, `InjErrLBA`, etc.) is the aux-number namespace for DIF error injection debugfs files.
  - Queue dump helpers assume established queue topology: IO/ELS/NVMELS/MBX WQs and their associated CQs/EQs.
