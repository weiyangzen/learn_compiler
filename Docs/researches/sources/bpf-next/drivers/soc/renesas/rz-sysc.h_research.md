# Research: sources/bpf-next/drivers/soc/renesas/rz-sysc.h

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/renesas/rz-sysc.h`
Purpose: Shared metadata ABI for Renesas RZ SYSC variants.

Important symbols/configuration: `struct rz_sysc_soc_id_init_data` defines family, expected ID, ID register location/masks, and optional `print_id()` hook. `struct rz_sysc_init_data` defines the SoC-ID metadata plus regmap readable/writeable callbacks and maximum register. The file declares the exported per-SoC init-data objects.

Dependencies/integration: Used by `rz-sysc.c` and each SoC-specific SYSC/SYS implementation.

Risks/study notes: The comment typo says `struct rz_syc_soc_id_init_data`; code is correct. This header is the contract that keeps the generic driver decoupled from concrete register maps.
