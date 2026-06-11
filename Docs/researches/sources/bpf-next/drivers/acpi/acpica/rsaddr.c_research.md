# Research: sources/bpf-next/drivers/acpi/acpica/rsaddr.c

Source group: `group-001027-6375e2bfe359`
Grouped report: `Docs/researches/groups/group-001027-6375e2bfe359_research.md`

## `sources/bpf-next/drivers/acpi/acpica/rsaddr.c`
Purpose: defines table-driven conversions for ACPI address resource descriptors (`Address16/32/64`, `ExtendedAddress64`) plus shared flag handling for address-class resources.

Important symbols/configuration:
- `acpi_rs_convert_address16/32/64`, `acpi_rs_convert_ext_address64`: `acpi_rsconvert_info` programs describing AML<->internal field moves.
- `acpi_rs_convert_general_flags`, `acpi_rs_convert_mem_flags`, `acpi_rs_convert_io_flags`: shared decoding/encoding of general and type-specific flag bytes.
- `acpi_rs_get_address_common`, `acpi_rs_set_address_common`: runtime helpers that apply the shared flag tables.

Dependencies:
- Relies on conversion engine opcodes/macros from `acresrc.h` and implementations in `rsmisc.c`.
- Uses AML/internal struct layouts from ACPICA headers.

Integration role:
- This is the core normalization layer for address descriptors. `rslist.c`/`rsmisc.c` invoke these tables during AML stream conversion; `rsdump*.c` later interprets the same fields for debugging.

Risks:
- Resource-type validation is narrow and encoded manually in `acpi_rs_get_address_common`; unsupported or future type values could be rejected here first.
- Extended address conversion does not process optional `resource_source`, unlike non-extended address forms visible here.

Study notes:
- The repeated `MOVE16/32/64` blocks show ACPICA’s pattern: contiguous field runs are copied as a batch, while flags/options are handled by dedicated opcodes.
- Generic resource types fall back to raw `type_specific` byte copy.
