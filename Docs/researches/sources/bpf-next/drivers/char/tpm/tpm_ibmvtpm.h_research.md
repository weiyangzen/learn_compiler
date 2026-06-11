# Research: sources/bpf-next/drivers/char/tpm/tpm_ibmvtpm.h

Source group: `group-001089-b3689be9da4c`
Grouped report: `Docs/researches/groups/group-001089-b3689be9da4c_research.md`

## `sources/bpf-next/drivers/char/tpm/tpm_ibmvtpm.h`
Purpose: protocol and state definitions for the IBM vTPM CRQ transport. Important symbols: packed `struct ibmvtpm_crq`, queue/device structs, CRQ init constants, message type IDs, and `CRQ_RES_BUF_SIZE`. Dependencies/integration: consumed directly by the VIO driver implementation and mirrors the hypervisor-visible CRQ wire format. Risks/study notes: ABI layout is critical; `rtce_buf` is typed `void __iomem *` although allocated with `kmalloc`, so follow how it is used.
