# Research: sources/bpf-next/drivers/pci/pcie/aspm.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/aspm.c`
- Main ASPM/L1SS/LTR policy engine. Outside `CONFIG_PCIEASPM` it still saves/restores LTR and L1SS state; under `CONFIG_PCIEASPM` it builds a link-state graph, computes safe capabilities from latency and topology, exposes sysfs controls, and programs Link/L1SS registers.
- Key symbols: `struct pcie_link_state` is the central model for per-link support/default/capable/enabled state; policy is controlled by boot/module parameters (`pcie_aspm=off|force`, `pcie_aspm.policy=`); major flows are `pcie_aspm_init_link_state()`, `pcie_config_aspm_link()`, `pci_{enable,disable}_link_state*()`, and L1SS save/restore helpers.
- Dependencies: uses `pci_bus_sem` plus `aspm_lock` for hierarchy-wide updates, common-clock retraining (`pcie_retrain_link()`), LTR enablement, power-state checks, and per-device saved PCI capability buffers.
- Risk/study notes: this file is ordering-sensitive. It explicitly disables ASPM L1 before touching L1 substate registers, preserves upstream/downstream sequencing rules, and assumes latency encodings/spec rules are followed by hardware. Best study path is `pcie_aspm_cap_init()` -> `pcie_aspm_check_latency()` -> `pcie_config_aspm_link()`.
