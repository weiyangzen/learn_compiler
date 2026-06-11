# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/Kconfig

Source group: `group-001975-0425eb50db3b`
Grouped report: `Docs/researches/groups/group-001975-0425eb50db3b_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/Kconfig`
Kconfig entry enabling the Chelsio RDMA driver as `CONFIG_INFINIBAND_CXGB4`.

Important symbols/configuration:
- `config INFINIBAND_CXGB4`
- `tristate`, producing module `iw_cxgb4` when built as `m`.
- Depends on `CHELSIO_T4`, `INET`, and `INFINIBAND_ADDR_TRANS`.
- Selects `CHELSIO_LIB` and `GENERIC_ALLOCATOR`.

Dependencies and integration role:
- Ties RDMA support to the Chelsio Ethernet driver stack and generic IP/address-translation RDMA support.
- Acts as the build gate for the `cxgb4` RDMA subtree.

Risks:
- Scope is explicitly T4/T5 in the prompt text; support expectations beyond that would be wrong.
- Hard dependency on `INET` means no build in minimal non-IP configurations.

Study notes:
- This file is purely build/config metadata; the real integration surface is the symbol name and its dependency/select graph.
