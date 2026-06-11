# Research: sources/bpf-next/drivers/net/ethernet/airoha/Makefile

Source group: `group-002382-1e2dc8860613`
Grouped report: `Docs/researches/groups/group-002382-1e2dc8860613_research.md`

## `sources/bpf-next/drivers/net/ethernet/airoha/Makefile`
Purpose: object composition for the Airoha Ethernet directory.

Important symbols/configuration:
- `obj-$(CONFIG_NET_AIROHA) += airoha-eth.o`
- `airoha-eth-y := airoha_eth.o airoha_ppe.o`
- `airoha-eth-$(CONFIG_DEBUG_FS) += airoha_ppe_debugfs.o`
- `obj-$(CONFIG_NET_AIROHA_NPU) += airoha_npu.o`

Dependencies:
- Bound directly to the Kconfig symbols above.
- Assumes companion sources `airoha_ppe.*`, `airoha_ppe_debugfs.*`, and `airoha_npu.*` exist elsewhere in the same directory.

Integration role:
- Builds the MAC/PPE path as a composite module/object and the NPU path as a separate one.
- DebugFS support is additive rather than a separate module.

Risks:
- The main Ethernet object is not standalone; it always links in PPE code when `CONFIG_NET_AIROHA` is enabled.
- Build behavior for flow stats is not visible here, so that feature is likely handled inside one of the linked source files.

Study notes:
- The split implies `airoha_eth.c` is the netdev/front-end/QDMA side, while PPE/NPU logic is factored into sibling units.
