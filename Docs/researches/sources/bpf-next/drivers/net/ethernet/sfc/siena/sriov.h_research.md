# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/sriov.h

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/sriov.h`
This is a Siena-only convenience wrapper layer for netdevice SR-IOV operations under `CONFIG_SFC_SIENA_SRIOV`. Each inline helper retrieves `struct efx_nic` from the netdev, validates inputs where needed (notably VLAN/QoS/protocol), and delegates to `efx->type->sriov_*` methods. Its integration role is to keep netdev-facing call sites small while preserving per-NIC dispatch. Risk is low, but behavior is compile-time gated and separate from the generic `sfc/sriov.*` path, so configuration drift between the two wrapper sets would matter.
