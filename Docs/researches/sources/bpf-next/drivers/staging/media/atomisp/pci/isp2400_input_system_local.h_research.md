# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_input_system_local.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_input_system_local.h`
Platform-local 2400 input-system details: aggregate session/channel config structs, extensive register-index alias macros from receiver defs, MIPI format enum, IRQ bitmask enum, and subsystem/MIPI-port offsets. It stitches together many lower-level hardware definition headers into one integration view. Risk/study note: this file is heavy on macro remapping and address math, so errors here would silently retarget register programming.
