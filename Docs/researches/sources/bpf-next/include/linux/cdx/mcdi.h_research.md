# Research: sources/bpf-next/include/linux/cdx/mcdi.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/cdx/mcdi.h`
Purpose: CDX MCDI firmware transaction layer definitions, including async command state, protocol context, transport hooks, and request/response buffer helpers. Important symbols are `enum cdx_mcdi_mode`, `enum cdx_mcdi_cmd_state`, `struct cdx_mcdi`, `cdx_mcdi_ops`, `struct cdx_mcdi_cmd`, `struct cdx_mcdi_iface`, RPC entry points, and `MCDI_*` buffer/field macros built on `cdx_dword`. Dependencies include mutexes, krefs, workqueues, rpmsg, remoteproc, waitqueues, and the CDX bitfield DSL; integration role is the firmware-control plane for CDX controllers. Risks/study notes: transaction state management is nontrivial (doorbell ownership, sequence ownership, retry/cancel states), and command timeout constants suggest different recovery paths including post-reset behavior.
