# Research: sources/bpf-next/sound/soc/sof/intel/byt.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/byt.c`
- Purpose: ACPI wrappers for Baytrail and Cherrytrail/Braswell that reuse Atom transport logic but supply platform descriptors, debug maps, suspend/resume behavior, and ACPI match/probe policy.
- Important symbols: debug maps `byt_debugfs` and `cht_debugfs`; shared probe `byt_acpi_probe`; ops tables `sof_byt_ops` and `sof_cht_ops`; descriptors `sof_acpi_baytrail{,cr}_desc` and `sof_acpi_cherrytrail_desc`; ACPI driver `snd_sof_acpi_intel_byt_driver`.
- Dependencies: relies on `atom.c` exports for IRQ, IPC, run/reset, machine selection, and debug dump; pulls in BYT-CR quirk detection to swap descriptors/IRQ index.
- Integration role: this file is the glue from ACPI-enumerated devices to the generic Atom engine, selecting the right firmware/topology filenames, SSP count, and debug register map per chip family.
- Risks/study notes: probe tolerates BIOSes with missing/invalid IMR mappings; `sof_byt_ops` advertises only 3 DAIs while `sof_cht_ops` advertises 6 from the shared `atom_dai` array; suspend/remove hard-reset the DSP and disable interrupts aggressively.
