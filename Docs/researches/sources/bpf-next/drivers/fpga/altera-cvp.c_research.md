# Research: sources/bpf-next/drivers/fpga/altera-cvp.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/altera-cvp.c`
- Purpose: FPGA manager for Intel/Altera CvP over PCIe, loading raw binary bitstreams through PCI config space or BAR-mapped MMIO.
- Important symbols: `struct altera_cvp_conf` stores PCI device, VSEC offset, write path, and version-specific `cvp_priv`; manager ops are `altera_cvp_write_init()`, `altera_cvp_write()`, and `altera_cvp_write_complete()`.
- Versioning/config: V1 uses dummy writes and 4-byte blocks; V2 adds credit throttling (`VSE_CVP_TX_CREDITS`), different clear-state handling, larger 4 KiB blocks, and longer timeouts; global `altera_cvp_chkcfg` enables optional config-error polling via sysfs `chkcfg`.
- Integration role: probes any Altera PCI device, locates vendor-specific capability `0x1172`, conditionally maps BAR0, and registers an `fpga_manager`.
- Risks/study notes: driver manually toggles `PCI_COMMAND_MEMORY` instead of `pci_enable_device()` to tolerate large unassigned BARs; write path assumes 32-bit word access semantics and treats sub-word tails specially; large bitstreams rely on periodic rather than continuous error checking.
