# Research: sources/bpf-next/drivers/net/ethernet/airoha/Kconfig

Source group: `group-002382-1e2dc8860613`
Grouped report: `Docs/researches/groups/group-002382-1e2dc8860613_research.md`

## `sources/bpf-next/drivers/net/ethernet/airoha/Kconfig`
Purpose: Kconfig surface for the Airoha Ethernet/NPU drivers.

Important symbols/configuration:
- `NET_VENDOR_AIROHA`: vendor menu gate, enabled on `ARCH_AIROHA` or `COMPILE_TEST`.
- `NET_AIROHA_NPU`: tristate for the Airoha NPU driver; selects `WANT_DEV_COREDUMP` and `REGMAP_MMIO`.
- `NET_AIROHA`: main Ethernet MAC driver; selects `NET_AIROHA_NPU` and `PAGE_POOL`.
- `NET_AIROHA_FLOW_STATS`: optional bool, default `y`, depends on both Ethernet and NPU support.

Dependencies:
- Standard Kconfig dependency/select machinery.
- The Ethernet driver is coupled to the NPU by `select NET_AIROHA_NPU`.

Integration role:
- Controls whether the Airoha objects in the local `Makefile` are built and whether optional flow-stat support is compiled in.

Risks:
- `depends on NET_DSA || !NET_DSA` under `NET_AIROHA` is effectively a tautology, so it documents intent poorly and does not constrain anything.
- `NET_AIROHA` unconditionally selects the NPU support, so the MAC driver cannot be built without that subsystem.

Study notes:
- This tree expects the Ethernet datapath and NPU pieces to be part of one feature set rather than independent options.
- `PAGE_POOL` selection signals the RX path is page-pool based, which matches `airoha_eth.c`.
