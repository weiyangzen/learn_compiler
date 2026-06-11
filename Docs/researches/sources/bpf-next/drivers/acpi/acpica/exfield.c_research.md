# Research: sources/bpf-next/drivers/acpi/acpica/exfield.c

Source group: `group-001023-765ece4f95e4`
Grouped report: `Docs/researches/groups/group-001023-765ece4f95e4_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exfield.c`
- Purpose: high-level field read/write dispatch for AML field units, including special address spaces.
- Important symbols: `acpi_ex_get_protocol_buffer_length()` maps serial-bus protocol IDs to transfer lengths; `acpi_ex_read_data_from_field()` chooses integer vs buffer return shape based on bit length and `CreateField`, special-cases SMBus/GSBus/IPMI/PlatformRt/FFH serial handlers, GPIO, and PCC internal-buffer reads; `acpi_ex_write_data_to_field()` mirrors write handling and invokes PCC handler only when the written offset corresponds to a COMD field.
- Dependencies: buffer/region-field argument evaluators, serial bus helpers, GPIO helpers, global-lock helpers, generic extract/insert helpers in `exfldio.c`.
- Integration role: executor entrypoint for AML field loads/stores before per-datum packing/unpacking logic takes over.
- Risks: PCC handling depends on byte offsets rather than field names by design; field reads may return integers or buffers depending on size/type, which affects callers; special address-space handling bypasses normal region-dispatch paths.
- Study notes: this file sets policy; the bit-level mechanics live in `exfldio.c`.
