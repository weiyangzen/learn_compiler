# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem_ops.h

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_imem_ops.h`
- Purpose: publishes the system-facing IMEM ops API and a few transport timeouts/session bounds.
- Important symbols: `IPC_READ_TIMEOUT`, `PSI_START_DEFAULT_TIMEOUT`, `BOOT_CHECK_DEFAULT_TIMEOUT`, `IP_MUX_SESSION_START/END`, prototypes for port/wwan/devlink operations.
- Dependencies/integration: included by WWAN port code, mux codec, devlink/flash code, and other callers that need transport entrypoints rather than raw IMEM internals.
- Risks/study notes: mostly interface contract; review together with `imem_ops.c` to understand which operations are synchronous, blocking, or phase-restricted.
