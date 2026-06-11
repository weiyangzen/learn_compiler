# Research: sources/bpf-next/drivers/acpi/acpica/rsdump.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsdump.c`
Purpose: debugger-only pretty-printer for internal ACPI resource descriptors and PCI routing tables.

Important symbols/configuration:
- Public debug helpers under `#ifdef ACPI_DEBUGGER`: `acpi_rs_dump_resource_list`, `acpi_rs_dump_irq_list`.
- Core interpreter: `acpi_rs_dump_descriptor`.
- Output helpers: `acpi_rs_out_*`, list dumpers, `acpi_rs_dump_resource_source`, `acpi_rs_dump_resource_label`, `acpi_rs_dump_address_common`.

Dependencies:
- Consumes dump-table metadata from `rsdumpinfo.c`.
- Uses ACPICA debug gating (`ACPI_IS_DEBUG_ENABLED`) and print APIs.

Integration role:
- Pure observability. It maps internal structs to human-readable output by interpreting `acpi_rsdump_info` tables.

Risks:
- Debug tables and struct layouts must stay synchronized; stale offsets would produce misleading dumps.
- `previous_target` carries implicit state between dump opcodes for list lengths; dump-table ordering is therefore semantic, not cosmetic.

Study notes:
- Address resources are printed in two stages: type-specific address flags first, then general flags.
- Resource source printing suppresses output when index is `0xFF`, but prints `"[Not Specified]"` for missing strings in other cases.
