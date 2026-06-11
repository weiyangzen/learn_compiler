# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/gdc_v2_defs.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/gdc_v2_defs.h`
Defines the GDC v2 token protocol, LUT sizing, interpolation coefficient encoding, register IDs, supported modes, and coordinate/dimension limits. It underpins GDC host/SP programming; study the packed-token comments closely, because LUT coefficient sign handling and bit-width assumptions are subtle and directly affect geometric correction correctness.
