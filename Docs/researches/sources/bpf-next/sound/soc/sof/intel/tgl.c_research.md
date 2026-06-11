# Research: sources/bpf-next/sound/soc/sof/intel/tgl.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/intel/tgl.c`
- Purpose: Tiger Lake family HDA DSP ops initialization plus chip descriptors for TGL/TGL-H/EHL/ADL-S.
- Important symbols: debugfs map tables for IPC3 and IPC4, `tgl_dsp_core_get()/put()`, global `sof_tgl_ops`, `sof_tgl_ops_init()`, and chip descriptors `tgl_chip_info`, `tglh_chip_info`, `ehl_chip_info`, `adls_chip_info`.
- Dependencies: extends `sof_hda_common_ops`, uses CNL/HDA IPC3 and IPC4 handlers, power-state setters, ICCMAX boot helper, and SoundWire helpers/constants from HDA code.
- Integration role: provides the shared runtime behavior used by the PCI descriptor tables in `pci-tgl.c`; ops are selected dynamically by `sdev->pdata->ipc_type`.
- Risks: the same global `sof_tgl_ops` is mutated differently for IPC3 vs IPC4. The file allocates `sdev->private` only for IPC4 mode. Core power-up/down path delegates non-primary cores to IPC PM ops but hard-powers core 0 locally.
- Study notes: this is the main transition point between IPC3-era and IPC4-era HDA behavior on the same hardware family.
