# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_global.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_global.h`
Top-level error enum for input-system APIs plus inclusion of ISP2400/2401 specific global headers. `input_system_err_t` spans both generic legacy errors and newer 2401 channel/port lifecycle failures. Integration role is cross-generation error normalization. Risk is that public meaning depends on which per-generation headers supply the rest of the types/constants.
