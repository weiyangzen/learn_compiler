# Research: sources/bpf-next/drivers/scsi/elx/libefc/efc.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/libefc/efc.h`
Purpose: umbrella header for libefc internals. It pulls in the major submodules and adds a few shared constants and tracing macros.

Important symbols/configuration: `EFC_MAX_REMOTE_NODES`, `NODE_SPARAMS_SIZE`, deletion-reason enums for initiator/target teardown, `EFC_FC_ELS_DEFAULT_RETRIES`, and state-machine trace macros for domain/node/nport paths.

Dependencies/integration: includes `efclib.h` plus submodule headers for SM, commands, domain, nport, node, fabric, device, and ELS. It is the common include for `.c` files in this subset.

Risks/study notes: trace macros rely on local variables like `evt`, `node`, `domain`, `nport`; they are convenient but context-sensitive. `EFC_FC_ELS_DEFAULT_RETRIES` is duplicated here and in `efclib.h`.
