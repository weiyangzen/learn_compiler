# Research: sources/bpf-next/drivers/ntb/hw/mscc/Makefile

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/mscc/Makefile`
Kbuild entry for the MicroSemi Switchtec NTB driver.

- Builds `ntb_hw_switchtec.o` when `CONFIG_NTB_SWITCHTEC` is enabled.
- Integration role: minimal one-object module wiring; actual implementation is outside the provided subset.
- Study note: no composite subobjects are listed here, so the Switchtec driver is packaged as a single translation unit in this tree view.
