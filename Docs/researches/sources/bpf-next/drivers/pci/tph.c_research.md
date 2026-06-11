# Research: sources/bpf-next/drivers/pci/tph.c

Source group: `group-002964-3ab0c1be9f54`
Grouped report: `Docs/researches/groups/group-002964-3ab0c1be9f54_research.md`

## `sources/bpf-next/drivers/pci/tph.c`
- Purpose: PCIe TLP Processing Hints support, including ACPI-derived Steering Tags, TPH enable/disable, ST-table programming, and save/restore.
- Important symbols:
  - `pci_tph_disabled`: global kernel-parameter-style kill switch controlled by `pci_no_tph()`.
  - ACPI-only path: `union st_info`, `tph_invoke_dsm()`, `tph_extract_tag()`, `pcie_tph_get_cpu_st()` to fetch per-CPU Steering Tags from root-port `_DSM`.
  - `pcie_tph_get_st_table_loc()` / `pcie_tph_get_st_table_size()`: inspect requester capability.
  - `pcie_enable_tph()` / `pcie_disable_tph()`: program requester mode and request type after intersecting device and root-port capability.
  - `pcie_tph_set_st_entry()`: safely disables TPH, updates ST entry in MSI-X or TPH capability space, then re-enables.
  - `pci_tph_init()`, `pci_save_tph_state()`, `pci_restore_tph_state()`: ext-cap save buffer support.
- Dependencies: PCIe extended capability access, MSI-X TPH tag writer, ACPI DSM plumbing, root-port lookup, and fields stored in `struct pci_dev` (`tph_cap`, `tph_mode`, `tph_req_type`, `tph_enabled`).
- Integration role: common PCI core support for drivers/platforms that want TPH steering but need capability negotiation and suspend/reset persistence.
- Risks:
  - ACPI `_DSM` is optional and version/function specific; failure yields no usable tag.
  - ST-table location matters: only capability-space tables are sized/saved here; MSI-X-backed tables use a different writer path.
  - Re-enabling after ST writes assumes requester-state transitions are safe and synchronized with callers.
- Study notes: the enable path computes the effective requester type as the minimum of endpoint and root-port support, which is the key compatibility rule.
