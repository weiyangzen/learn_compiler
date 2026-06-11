# Research: sources/bpf-next/drivers/net/ethernet/sfc/sriov.h

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/sriov.h`
Declares the generic SR-IOV wrapper functions when `CONFIG_SFC_SRIOV` is enabled. It is a thin public interface for the implementations in `sriov.c` and does not carry logic itself. Integration-wise this is the common include point outside Siena-specific code. Risk is minimal; the main study value is understanding which operations are expected to be surfaced through `efx->type`.
