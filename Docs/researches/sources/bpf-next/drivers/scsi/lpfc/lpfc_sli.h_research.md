# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_sli.h

Source group: `group-003230-c0143aa3a20e`
Grouped report: `Docs/researches/groups/group-003230-c0143aa3a20e_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_sli.h`
- Purpose: core LPFC transport header for both SLI-3 and SLI-4; it defines the driver’s main command, mailbox, ring, and I/O-buffer state containers.
- Important symbols/config: `struct lpfc_iocbq` is the central per-I/O object with WQE/IOCB storage, callback hooks, context union, and many `cmd_flag` bits (`LPFC_IO_FCP`, `LPFC_IO_NVME`, `LPFC_IO_VMID`, timeout/abort flags). `LPFC_MBOXQ_t` wraps mailbox commands plus saved caller context. `struct lpfc_sli_ring`, `struct lpfc_sli`, and `struct lpfc_io_buf` model ring state, global SLI state, and DMA-backed command buffers.
- Dependencies: heavily tied to kernel list/lock/timer/waitqueue types and to LPFC-specific hardware/types from other headers (`IOCB_t`, `MAILBOX_t`, `lpfc_wqe128`, `lpfc_queue`, NVMe/FC/SCSI objects).
- Integration role: this is the shared ABI between submission/completion paths, mailbox management, timeout/abort logic, and upper-layer SCSI/NVMe plumbing.
- Risks: structure reuse is extremely dense, with many unions and callback/context overloads; SLI-3 and SLI-4 layouts coexist in the same objects; correctness depends on flag discipline and lifetime/locking around `context_un`, `rsp_iocb`, `io_buf`, and queue membership lists.
- Study notes: trace `iotag`/`sli4_xritag` allocation, how `lpfc_io_buf.cur_iocbq` embeds the active IOCB, and which `cmd_flag` combinations are legal for FCP, NVMe, mailbox, and VMID-tagged I/O.
