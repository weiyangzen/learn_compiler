# Research: sources/bpf-next/drivers/comedi/Makefile

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/comedi/Makefile`
- Purpose: build wiring for the Comedi core and bus-specific helper modules.
- Important symbols: `ccflags-$(CONFIG_COMEDI_DEBUG) := -DDEBUG`; `comedi-y := comedi_fops.o range.o drivers.o comedi_buf.o`; `comedi-$(CONFIG_PROC_FS) += proc.o`.
- Dependency/build role: `obj-$(CONFIG_COMEDI)` builds the core `comedi.o` plus always descends into `kcomedilib/` and `drivers/`; PCI/PCMCIA/USB wrapper modules are built only when their family configs are enabled.
- Integration role: this file is the link between the Kconfig matrix and the actual object graph of the subsystem.
- Risks: debug logging is globally compile-time gated; omission of a family config simply drops that wrapper module from the build even if individual leaf drivers are enabled elsewhere.
- Study notes: the core is intentionally small here; most driver proliferation lives under `drivers/`.
