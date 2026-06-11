# Research: sources/bpf-next/drivers/pci/pci-pf-stub.c

Source group: `group-002959-2c8b6a13e351`
Grouped report: `Docs/researches/groups/group-002959-2c8b6a13e351_research.md`

## `sources/bpf-next/drivers/pci/pci-pf-stub.c`
- Purpose: minimal stub PF driver for selected SR-IOV Physical Functions that need binding only to expose generic SR-IOV configuration support.
- Important symbols: whitelist `pci_pf_stub_whitelist[]` (currently Amazon `0x0053`); probe logger `pci_pf_stub_probe()`; `pf_stub_driver` with `sriov_configure = pci_sriov_configure_simple`.
- Dependencies/config: standard PCI module driver framework plus SR-IOV core helper.
- Integration role: lets otherwise driverless PF devices participate in generic VF enable/disable flows by being intentionally claimed by a no-op driver.
- Risks/study notes: functionality is limited to ownership and SR-IOV configuration; any PF-specific management is absent; usefulness is entirely whitelist-driven.
