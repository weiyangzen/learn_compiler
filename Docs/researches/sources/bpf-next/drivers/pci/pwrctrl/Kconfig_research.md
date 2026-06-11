# Research: sources/bpf-next/drivers/pci/pwrctrl/Kconfig

Source group: `group-002962-5ecf038d877d`
Grouped report: `Docs/researches/groups/group-002962-5ecf038d877d_research.md`

## `sources/bpf-next/drivers/pci/pwrctrl/Kconfig`
- Purpose: defines Kconfig symbols for the PCI power-control subsystem and its drivers.
- Important symbols/configuration: `PCI_PWRCTRL` is the core tristate; `PCI_PWRCTRL_PWRSEQ` selects `POWER_SEQUENCING`; `PCI_PWRCTRL_GENERIC` builds the generic slot/endpoint driver; `PCI_PWRCTRL_TC9563` builds the Toshiba TC9563-specific driver, defaults to module on `ARCH_QCOM`, and depends on `I2C`.
- Dependencies: power-control layers explicitly select `PCI_PWRCTRL`; pwrseq-backed variants select `POWER_SEQUENCING`. Deprecated aliases `HAVE_PWRCTL` and `PCI_PWRCTL_PWRSEQ` preserve older naming.
- Integration role: build-time feature gate for the new `drivers/pci/pwrctrl/` subsystem.
- Risks: deprecated symbols can mask migration issues; `PCI_PWRCTRL` itself has no prompt, so it is intended as an internal dependency rather than a directly user-facing option.
- Study notes: the `compatible`-driven platform drivers in this directory rely on these symbols rather than direct coupling from generic PCI enumeration.
