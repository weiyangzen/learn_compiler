# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/Makefile

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/Makefile`
- Purpose: object composition for the IDPF kernel module.
- Important symbols/configuration: `obj-$(CONFIG_IDPF) += idpf.o`; always-linked core objects include controlq, device/init, ethtool, virtchnl, txrx, VF dev, `xdp.o`, and `xsk.o`. `idpf_singleq_txrx.o` is conditional on `CONFIG_IDPF_SINGLEQ`; PTP pieces are conditional on `CONFIG_PTP_1588_CLOCK`.
- Dependencies: Kconfig symbols from `Kconfig`; source file layout under `drivers/net/ethernet/intel/idpf/`.
- Integration role: shows the driver’s coarse module boundaries and which functionality is optional versus mandatory.
- Risks: feature presence in the runtime driver may differ significantly depending on `CONFIG_IDPF_SINGLEQ` and `CONFIG_PTP_1588_CLOCK`, so code reading should track those compile-time branches.
- Study notes: this is the quickest map of subsystem split: control queue, virtchnl, tx/rx, IDC, XDP/XSK, and optional PTP/singleq support.
