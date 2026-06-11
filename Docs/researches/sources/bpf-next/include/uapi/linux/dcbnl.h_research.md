# Research: sources/bpf-next/include/uapi/linux/dcbnl.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/dcbnl.h`
Purpose: comprehensive netlink ABI for Data Center Bridging configuration, negotiation state, and application priority mapping. Important symbols: IEEE/CEE capability structs (`ieee_ets`, `ieee_pfc`, `ieee_qcn`, `cee_pg`, `cee_pfc`, `dcb_app`), top-level `struct dcbmsg`, and the large enum families `dcbnl_commands`, `dcbnl_attrs`, `ieee_attrs`, `cee_attrs`, `dcbnl_*_attrs`, plus DCBX capability/feature flags. Dependencies/integration: generic netlink control plane for NIC drivers exposing ETS, PFC, APP, QCN, buffers, and DCBX negotiation; many nested attributes correspond directly to the structs. Risks/study notes: this is a layered ABI with both IEEE and legacy CEE views, so similar concepts appear twice; enums and nested attribute numbering are compatibility-critical, and comments document units/encodings that callers must preserve.
