# Research: sources/bpf-next/drivers/edac/octeon_edac-pci.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/octeon_edac-pci.c`
- Purpose: polling EDAC driver for Octeon PCI controller status/error bits.
- Important symbols:
  - `octeon_pci_poll()` reads `CVMX_NPI_PCI_CFG01`, reports parity and non-parity errors through EDAC PCI helpers, and clears each sticky bit after reporting.
  - `octeon_pci_probe()` allocates/registers `edac_pci_ctl_info` and assigns the poll handler.
- Dependencies: Octeon NPI/PCI register accessors, EDAC PCI core, platform driver.
- Integration role: lightweight platform EDAC device named `octeon_pci_edac`.
- Risks: poll-only, no interrupt path; the probe error path returns `res` initialized to `0`, so failure after allocation can return success-like status if `edac_pci_add_device()` fails.
- Study notes: this is a minimal wrapper over one config register.
