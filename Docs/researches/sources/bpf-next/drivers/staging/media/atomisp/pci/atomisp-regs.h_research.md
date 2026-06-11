# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp-regs.h

Source group: `group-003319-cffd7cfeda81`
Grouped report: `Docs/researches/groups/group-003319-cffd7cfeda81_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp-regs.h`
- Purpose: central register/bitfield definition header for AtomISP PCI, interrupt, power, CSI, and ISP2401 receiver tuning registers.
- Important symbols/configuration: PCI/MSI offsets (`PCI_MSI_*`, `PCI_INTERRUPT_CTRL`), MRFLD CSI control bits (`MRFLD_PCI_CSI_CONTROL_*`), power/DVFS registers (`MRFLD_ISPSSPM0`, `ISPSSPM1`, `ISP_FREQ_*`), CSI2 delay/settle register addresses for ports A/B/C, and lane-config packing constants.
- Dependencies: pure macro header with no code, intended for low-level PCI/MMIO programming paths.
- Integration role: this is binary-tooling-relevant hardware metadata. Any PCI driver or bring-up code touching AtomISP registers uses these offsets and masks to configure transport, clocks, interrupts, and CSI timing.
- Risks and study notes: heavily SoC-specific magic numbers are mixed in one file, so using the wrong constants on the wrong generation would be easy; units are implicit in many frequency/timing macros; CSI settle/term enable addresses are absolute MMIO-style constants, which makes correct port selection critical.
