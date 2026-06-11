# Research: sources/bpf-next/sound/soc/intel/atom/sst/Makefile

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst/Makefile`
- Purpose: Build wiring for the legacy Intel SST core and enumeration frontends.
- Important symbols/config: `snd-intel-sst-core-y := sst.o sst_ipc.o sst_stream.o sst_drv_interface.o sst_loader.o sst_pvt.o`; optional `sst_pci.o` and `sst_acpi.o`.
- Dependencies: Controlled by `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM`, `..._PCI`, and `..._ACPI`.
- Integration role: Shows the core object split: transport/control (`sst_ipc.o`, `sst_pvt.o`), stream lifecycle (`sst_stream.o`), ALSA-facing wrapper (`sst_drv_interface.o`), and firmware loading (`sst_loader.o`).
- Risks: None in code, but build-time selection matters: core object can exist without a particular enumeration frontend.
- Study notes: Useful roadmap for reading order; the object list mirrors the runtime layering well.
