# Research: sources/bpf-next/drivers/gpio/gpio-thunderx.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-thunderx.c`
- Purpose: Cavium ThunderX/OCTEON-TX PCI GPIO driver with per-line MSI-X backed IRQs.
- Important symbols/config: `struct thunderx_gpio`, `struct thunderx_line`, `bit_cfg_reg()`, `intr_reg()`, `invert_mask`/`od_mask`, `GLITCH_FILTER_400NS`, hierarchical GPIO IRQ chip mapped to MSI parent domain.
- Dependencies/integration: PCI BAR0 MMIO, `pci_enable_msix_range()` for one MSI-X vector per line, gpiolib IRQ-domain push/pop to associate child GPIO IRQs with parent MSI IRQs.
- Risks/study notes: open-drain mode is hardware-quirky and mirrored in software using inversion plus OD masks; non-GPIO muxed pins are only rejected at request/use time, not hidden from the line count.
