# Research: sources/bpf-next/drivers/usb/typec/Makefile

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/typec/Makefile`
- Purpose: build rules for the Type-C core, subdirectories, and controller drivers.
- Important configuration mapping: `typec-y := class.o mux.o bus.o pd.o retimer.o mode_selection.o`; conditional objects for ACPI port mapping and specific controllers.
- Dependencies: object inclusion is keyed to Kconfig symbols such as `CONFIG_TYPEC`, `CONFIG_TYPEC_TCPM`, `CONFIG_TYPEC_UCSI`, `CONFIG_TYPEC_TPS6598X`, and controller-specific symbols.
- Integration role: ties Kconfig results to compilation units and subdirectories (`altmodes/`, `tcpm/`, `ucsi/`, `tipd/`, `mux/`).
- Risk/study note: `tipd/` is gated by `CONFIG_TYPEC_TPS6598X`, not a generic “TIPD” symbol, so that directory is narrower than its name suggests.
