# Research: sources/bpf-next/drivers/acpi/acpica/evgpeblk.c

Source group: `group-001022-210ba777c43e`
Grouped report: `Docs/researches/groups/group-001022-210ba777c43e_research.md`

## `sources/bpf-next/drivers/acpi/acpica/evgpeblk.c`
- Purpose: allocate, initialize, install, initialize-at-runtime, and delete GPE blocks and their per-register/per-event metadata.
- Important symbols: static `acpi_ev_install_gpe_block`, static `acpi_ev_create_gpe_info_blocks`, `acpi_ev_create_gpe_block`, `acpi_ev_initialize_gpe_block`, `acpi_ev_delete_gpe_block`.
- Dependencies: event mutex plus GPE spinlock, interrupt-block lookup/creation, hardware GPE writes/disables, namespace walking for `_Lxx/_Exx` discovery.
- Integration role: converts FADT-defined or device-defined GPE ranges into ACPICA runtime structures, clears/disables hardware registers, attaches the block to an interrupt source, then scans namespace methods to populate dispatch metadata.
- Risks: list insertion/removal spans both a mutex and a spinlock; cleanup paths must free partially-built register/event arrays correctly. `acpi_ev_delete_gpe_block` returns the mutex-release status at exit, which can obscure earlier failure causes.
- Study notes: the register layout assumption is explicit: first half status registers, second half enable registers; event numbering is derived as `base + bit_index`.
