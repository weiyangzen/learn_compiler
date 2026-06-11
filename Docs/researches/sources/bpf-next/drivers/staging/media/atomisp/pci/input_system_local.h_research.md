# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_local.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_local.h`
Private/local input-system type layer. It defines local enums, forward declarations, control-network configs, input-switch configs, RX mode/compression enums, and `struct rx_cfg_s` describing per-port receive setup (`mode`, port id, timeout counters, `is_two_ppc`). It bridges generic code to generation-specific headers via trailing includes. Risks: dense low-level type indirection and mixed 2400/2401 assumptions in one header.
