# Research: sources/bpf-next/arch/powerpc/platforms/pseries/eeh_pseries.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/eeh_pseries.c`
- Purpose: pSeries platform implementation of EEH (Enhanced Error Handling) over RTAS, including PE discovery, state query, reset, log retrieval, bridge reconfiguration, and limited error injection.
- Important symbols/config: RTAS tokens are resolved in `eeh_pseries_init()`. `pseries_eeh_init_edev()` is central: it computes `pe_config_addr`, enables EEH on a temporary PE, classifies bridge/root/downstream capabilities, and inserts the device into the EEH PE tree.
- Dependencies/integration: integrates with generic EEH core via `struct eeh_ops`, with PCI DT state via `pci_dn`/`eeh_dev`, and with RTAS helpers for config-space access and PE operations. `ppc_md.pcibios_bus_add_device` is overridden so new PCI devices get EEH setup automatically.
- Risks/study notes: fallback handling exists for old/new RTAS calls (`get-config-addr-info`, `read-slot-reset-state`). Some paths are virtualization-aware (`CONFIG_PCI_IOV`, VF allow-unfreeze). Several failures degrade to “unsupported on device” rather than panicking, but initialization during kdump/reset may issue broad PHB resets.
