# Research: sources/bpf-next/include/linux/ulpi/interface.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/ulpi/interface.h`
Purpose: defines the ULPI register-access interface implemented by a controller-facing provider. Important symbols are `struct ulpi_ops` with `read`/`write`, plus `ulpi_register_interface` and `ulpi_unregister_interface`. Dependencies are intentionally small (`linux/types.h`, forward declarations), and its integration role is to let a USB controller expose ULPI transport so ULPI drivers can bind on top. Risk: all higher-level ULPI operations ultimately trust these callbacks for register semantics and error propagation.
