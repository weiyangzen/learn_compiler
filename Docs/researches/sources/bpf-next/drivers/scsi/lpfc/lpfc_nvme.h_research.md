# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_nvme.h

Source group: `group-003228-29e962036d8b`
Grouped report: `Docs/researches/groups/group-003228-29e962036d8b_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_nvme.h`

Purpose: shared NVMe/NVMe-target definitions for `lpfc`, including transport-facing private structures, limits, async exchange context state/flags, and cross-file function declarations.

Important symbols/configuration:
- Initiator constants: `LPFC_NVME_DEFAULT_SEGS`, `LPFC_NVME_ERSP_LEN`, `LPFC_NVME_WAIT_TMO`, `LPFC_NVME_EXPEDITE_XRICNT`, `LPFC_NVME_MAX_FB`, `LPFC_NVME_LS_TIMEOUT`.
- Target constants: `LPFC_NVMET_DEFAULT_SEGS`, RQ posting defaults, `LPFC_NVMET_WAIT_TMO`, `LPFC_NVMET_SUCCESS_LEN`, MRQ sizing.
- `lpfc_ndlp_get_nrport(ndlp)`: macro hides `ndlp->nrport` when `NVME_XPT_UNREG_WAIT` is set; important for unregister race avoidance.
- Transport private structs:
  - `lpfc_nvme_qhandle`: queue binding metadata.
  - `lpfc_nvme_lport`: vport pointer plus initiator-side stats counters.
  - `lpfc_nvme_rport`: backpointers to lport, transport rport, and `ndlp`.
  - `lpfc_nvme_fcpreq_priv`: per-request storage of `lpfc_io_buf`.
  - `lpfc_nvmet_tgtport`: target-port private state plus extensive stats.
  - `lpfc_nvmet_ctx_info`: per-CPU/per-MRQ freelist metadata for target IO contexts.
  - `lpfc_async_xchg_ctx`: core target-side exchange context; carries request state, flags, DMA buffer ownership, hardware queue, and debug timestamps.
- `LPFC_NVME_STE_*` and `LPFC_NVME_*` flag values define the target-side state machine contract used throughout `lpfc_nvmet.c`.

Dependencies and integration:
- Includes public NVMe headers: `<linux/nvme.h>`, `<linux/nvme-fc-driver.h>`, `<linux/nvme-fc.h>`.
- Exposes cross-file APIs used by both initiator and target implementations, especially LS request/response helpers and target abort/response helpers.

Risks:
- `lpfc_async_xchg_ctx` is the key shared concurrency object; misuse of `state`, `flag`, or `rqb_buffer` ownership will break abort/release ordering.
- The `lpfc_ndlp_get_nrport` macro bakes policy into a macro rather than a function; callers need to understand it masks a real pointer during unregister wait.
- Segment-limit constants are transport-visible and tied to comment assumptions about page alignment and SGL layout.

Study notes:
- This header is effectively the NVMe control-plane/data-plane contract between `lpfc_nvme.c` and `lpfc_nvmet.c`.
- The target code is easiest to follow if you memorize the `LPFC_NVME_STE_*` progression and the meanings of `LPFC_NVME_ABORT_OP`, `LPFC_NVME_XBUSY`, `LPFC_NVME_CTX_RLS`, and `LPFC_NVME_TNOTIFY`.
