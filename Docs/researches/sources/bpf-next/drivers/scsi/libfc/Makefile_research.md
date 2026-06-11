# Research: sources/bpf-next/drivers/scsi/libfc/Makefile

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/libfc/Makefile`
- Purpose: build manifest for the `libfc` Fibre Channel library.
- Important symbols/configuration: `obj-$(CONFIG_LIBFC) += libfc.o` and the `libfc-objs` list.
- Dependencies: compilation is gated entirely by `CONFIG_LIBFC`; object aggregation includes discovery, exchange, ELS/CT, frame, local/remote port, FCP, and NPIV support units.
- Integration role: defines `libfc.o` as a multi-object convenience library used by FC/FCoE initiator/target drivers.
- Risks: none in logic, but object ordering matters for symbol resolution only insofar as normal kernel build handles it.
- Study notes: files covered in this work item (`fc_disc.o`, `fc_elsct.o`, `fc_exch.o`) are central protocol/control-plane pieces rather than data-path-only helpers.
