# Research: sources/bpf-next/drivers/net/ethernet/sfc/sriov.c

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/sriov.c`
Implements generic non-inline SR-IOV netdevice wrappers for the broader `sfc` driver under `CONFIG_SFC_SRIOV`. Each function validates user-facing parameters where appropriate and forwards to `efx->type->sriov_*` hooks, mirroring the Siena-specific inline header but for the generic build path. Its integration role is to provide exported/common call sites for NIC families that support SR-IOV. Study note: this duplicates the validation pattern seen in the Siena-local wrapper header, so keeping both paths behaviorally aligned matters.
