# Research: sources/bpf-next/drivers/comedi/drivers/adv_pci1710.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adv_pci1710.c`
- Multi-board Advantech PCI-1710/1711/1713/1731 driver with AI, optional AO, DI/DO, and a user 8254 counter. Core symbols are the shared PCI171X register map, per-board range tables/flags, `pci1710_private` (`ctrl`, `ctrl_ext`, `mux_scan`, saved chanlist segment, AO range cache), AI chanlist normalization in `pci1710_ai_check_chanlist()`, and channel-tag verification in `pci1710_ai_read_sample()`.
- Integration uses PCI auto-config, BAR2 I/O, 10 MHz 8254 pacer, and optional IRQ-driven async AI with FIFO or per-sample wakeups. Visible risks: PCI-1710 vs PCI-1710HG cannot be distinguished by normal device ID matching, external-start logic is stateful (`ai_et`/`ctrl_ext`), and async AI depends on the hardware channel tag except on PCI-1713 where that validation is unavailable.
