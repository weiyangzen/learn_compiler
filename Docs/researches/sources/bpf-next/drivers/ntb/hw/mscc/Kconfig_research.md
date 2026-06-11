# Research: sources/bpf-next/drivers/ntb/hw/mscc/Kconfig

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/mscc/Kconfig`
Build-time configuration entry for the MicroSemi Switchtec NTB driver.

- Defines `CONFIG_NTB_SWITCHTEC` as a tristate.
- Uses `select PCI_SW_SWITCHTEC`, indicating this NTB support shares the hardware interface with the Switchtec management driver and depends on that support being built.
- Integration role: enables `ntb_hw_switchtec.o` through the local `Makefile`.
- Study note: unlike the Intel Kconfig, this one declares a functional dependency via `select`, not just architecture gating.
