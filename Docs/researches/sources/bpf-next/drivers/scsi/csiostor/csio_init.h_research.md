# Research: sources/bpf-next/drivers/scsi/csiostor/csio_init.h

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_init.h`
- Purpose: shared init/OS glue header exposing driver identity, transport templates, INTx callback signatures, lnode host helpers, debugfs helpers, and lock-wrapped SCSI ioreq freelist helpers.
- Important symbols/config: `CSIO_DRV_AUTHOR`, `CSIO_DRV_DESC`, `CSIO_DRV_VERSION`, `csio_ln_to_shost()`, `csio_get_scsi_ioreq_lock()`, `csio_put_scsi_ioreq_lock()`, and interrupt callback prototypes `csio_scsi_intx_handler()` / `csio_fwevt_intx_handler()`.
- Dependencies: Linux PCI/Ethernet/SCSI/FC transport headers plus driver-local `csio_scsi.h`, `csio_lnode.h`, `csio_rnode.h`, `csio_hw.h`.
- Integration role: bridges OS-facing SCSI/FC host structures with driver-private lnode/ioreq objects, especially in interrupt-time completion and init/teardown code.
- Risks: the inline freelist helpers encode lock choices (`scsim->freelist_lock` vs `hw->lock`) that callers must respect; misuse elsewhere could introduce subtle IRQ-context races.
- Study notes: treat this as the interface layer between platform glue and deeper storage logic, not as an algorithm-heavy file.
