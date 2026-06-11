# Research: sources/bpf-next/drivers/comedi/drivers/amplc_pci236.c

Source group: `group-001202-571f40aaadfc`
Grouped report: `Docs/researches/groups/group-001202-571f40aaadfc_research.md`

## `sources/bpf-next/drivers/comedi/drivers/amplc_pci236.c`
- Purpose: Thin PCI-specific wrapper for the Amplicon PCI236 digital I/O board. Most functional behavior is delegated to common code shared with related boards.
- Important symbols/config: PLX9052-backed interrupt control macros `PCI236_INTR_DISABLE`/`PCI236_INTR_ENABLE`; callback pair `pci236_intr_update_cb()` and `pci236_intr_chk_clr_cb()`; static board descriptor `pc236_pci_board` passed into shared attach logic.
- Integration role: `pci236_auto_attach()` enables the PCI device, records the PLX local configuration register base (`lcr_iobase`) and board I/O base, then hands off to `amplc_pc236_common_attach()` with the IRQ and `IRQF_SHARED`. The local file mainly adapts PCI236 interrupt semantics to the common `pc236` infrastructure.
- Dependencies: `amplc_pc236.h` for `struct pc236_private`, `struct pc236_board`, and shared attach logic; `plx9052.h` for interrupt CSR bits; Comedi PCI helpers.
- Risks/study notes: almost all behavior is outside this file, so review of interrupt semantics is incomplete without `amplc_pc236_common_attach()`. Locally, correctness depends on the PLX9052 latch-clear sequence in `pci236_intr_update_cb()`: both enable/disable paths also clear the interrupt. The visible file is a glue layer, not the main device implementation.
