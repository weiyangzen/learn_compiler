# Research: sources/bpf-next/drivers/power/sequencing/pwrseq-pcie-m2.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/sequencing/pwrseq-pcie-m2.c`
Purpose: pwrseq provider for PCIe M.2 connectors, modeling shared regulators and optional `W_DISABLE_1#` / `W_DISABLE_2#` GPIOs as named targets such as `pcie` and `uart`.

Important symbols/config: connector-specific target tables for Key E and Key M; shared unit `pwrseq_pcie_m2_vregs_unit_data`; GPIO-backed units `pcie-enable` and `uart-enable`; `pwrseq_pcie_m2_match()` uses OF graph remote-endpoint parent matching to associate consumers with the connector. The Key E path also has a hardcoded 50 ms post-enable delay.

Dependencies/integration: regulators, GPIOs, OF graph, pwrseq core, and PCI bus notifiers. For Qualcomm WCN7850 PCI devices (`vendor == PCI_VENDOR_ID_QCOM`, `device == 0x1107`), the driver dynamically creates a serdev device plus a synthetic Bluetooth DT node using OF changesets.

Risks/study notes: the serdev/changeset hotplug path is the hardest part and deserves close tracing for add/remove cleanup. The 50 ms delay is explicitly marked as a workaround/FIXME, and the special-casing of WCN7850 means this provider currently embeds protocol-specific policy.
