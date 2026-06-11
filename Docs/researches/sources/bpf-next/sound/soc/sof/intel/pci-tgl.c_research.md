# Research: sources/bpf-next/sound/soc/sof/intel/pci-tgl.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/intel/pci-tgl.c`
- Purpose: PCI ID table and `sof_dev_desc` catalog for Tiger Lake family and related Intel HDA/SOF platforms (`tgl`, `tglh`, `ehl`, `adl*`, `rpl*`), then registration of the `snd_sof_pci_intel_tgl_driver`.
- Important symbols: multiple `static const struct sof_dev_desc` instances set machine tables, chip descriptors, IPC3/IPC4 support masks, firmware/library/topology search paths, nocodec topology names, and ops hooks (`&sof_tgl_ops`, `sof_tgl_ops_init`, `hda_ops_free`).
- Dependencies: relies on ACPI machine match tables from `sound/soc-acpi-intel-match.h`, chip descriptors from `tgl.c`, HDA PCI probe/remove/power management helpers from `hda.h` and `sof-pci-dev.h`.
- Integration role: this file is the platform-to-runtime binding layer; PCI ID selection chooses the exact chip info and firmware path layout without adding platform-specific probe logic here.
- Risks: platform differentiation is mostly table-driven, so wrong `chip_info`, firmware path, or `nocodec_tplg_filename` would misroute the whole boot path; `adl_desc`/`adln_desc` reuse `tgl_chip_info`, which is intentional in code but worth verifying when studying silicon differences.
- Study notes: compare per-platform `default_fw_path`/`default_lib_path`/`default_fw_filename` first; these are the most visible ABI/runtime knobs in this file.
