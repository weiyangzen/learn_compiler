# Research: sources/bpf-next/arch/powerpc/platforms/pseries/pci.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/pci.c`
- Purpose: pSeries PCI support glue, mainly final platform fixups plus SR-IOV PE mapping support when `CONFIG_PCI_IOV` is enabled.
- Key symbols/config: SR-IOV path builds `pe_map_bar_entry` arrays, calls RTAS `RTAS_FN_IBM_OPEN_SRIOV_MAP_PE_NUMBER`, records resulting PE numbers in `pci_dn->pe_num_map`, and installs `ppc_md.pcibios_sriov_enable/disable` in `pSeries_final_fixup()`. Non-SR-IOV logic includes Winbond IDE quirk handling and root-bridge link-speed parsing from `ibm,pcie-link-speed-stats`.
- Dependencies/integration/risk: depends on OF `pci_dn`, RTAS data buffer locking, PHB BUID/config address helpers, and generic PCI fixup infrastructure. Study notes: `pseries_associate_pes()` overwrites one entry per VF while iterating BARs, so firmware interface expectations matter; resource probing uses OF speed properties rather than config-space training state.
