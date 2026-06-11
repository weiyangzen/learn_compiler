# Research: sources/bpf-next/drivers/s390/char/vmcp.c

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/vmcp.c`
- Purpose: misc device exposing z/VM CP diagnose-8 command execution with per-file-session response buffering.
- Important symbols/config: `struct vmcp_session`, optional CMA-backed response allocation (`vmcp_cma_reserve()`, `vmcp_response_alloc()`), `vmcp_write()` issuing `cpcmd()`, and ioctls `VMCP_GETCODE`/`VMCP_SETBUF`/`VMCP_GETSIZE`.
- Dependencies/integration/risks/study notes: depends on z/VM detection, CMA, `asm/cpcmd.h`, and CAP_SYS_ADMIN; response buffers are lazily allocated and sized by userspace within a bounded order. Visible risks are truncation/oversize behavior being largely left to `cpcmd()`, and the driver’s interface being command/response oriented rather than stream oriented.
