# Research: sources/bpf-next/drivers/crypto/caam/blob_gen.c

Source group: `group-001224-9d881be293c8`
Grouped report: `Docs/researches/groups/group-001224-9d881be293c8_research.md`

## `sources/bpf-next/drivers/crypto/caam/blob_gen.c`
- Purpose: CAAM blob encapsulation/decapsulation helper exported to other kernel users via `caam_process_blob()`, with init/exit helpers that borrow a job ring.
- Important symbols/dependencies: `CAAM_BLOB_DESC_BYTES_MAX` bounds descriptor allocation; `caam_blob_job_done()` bridges async JR completion into a stack `completion`; `check_caam_state()` inspects secure/trusted mode; `caam_process_blob()` builds a CAAM job descriptor with optional protected-key handling (`OP_PCL_BLOB_BLACK`, `OP_PCL_BLOB_EKT`) and DMA-maps input/output buffers.
- Risks/study notes: function is synchronous from the caller’s perspective and assumes the JR path reports normal work as `-EINPROGRESS`; it warns but still proceeds when hardware is not in secure/trusted mode, meaning blob generation may fall back to an insecure test key.
