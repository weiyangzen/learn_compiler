# Research: sources/bpf-next/drivers/net/ethernet/ibm/Kconfig

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/Kconfig`
Top-level Kconfig menu for IBM Ethernet drivers on PowerPC/IBM bus platforms.

- Purpose: gates IBM vendor submenu via `NET_VENDOR_IBM`, then exposes `IBMVETH`, `EHEA`, `IBMVNIC`, and includes `emac/Kconfig`.
- Important config/deps: `NET_VENDOR_IBM` depends on `PPC_PSERIES || PPC_DCR || (IBMEBUS && SPARSEMEM)`; `IBMVETH_KUNIT_TEST` requires built-in `KUNIT=y && IBMVETH=y`.
- Integration role: build-time feature selection and platform scoping for the IBM Ethernet subtree.
- Risks: `IBMVETH_KUNIT_TEST` is intentionally strict and will not build for module/test-all combinations unless conditions match exactly.
- Study notes: `source "drivers/net/ethernet/ibm/emac/Kconfig"` makes EMAC part of the same vendor tree rather than a separate top-level vendor menu.
