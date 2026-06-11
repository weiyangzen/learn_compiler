# Research: sources/binutils-gdb/gold/binary.h

Source group: `group-000430-0f0e2c618fd7`
Grouped report: `Docs/researches/groups/group-000430-0f0e2c618fd7_research.md`

## `sources/binutils-gdb/gold/binary.h`
- Purpose: declares the `Binary_to_elf` adapter class for raw binary inputs.
- Important symbols:
  - Public API: constructor with target machine/class/endianness plus filename, `convert`, `converted_data`, `converted_data_leak`, `converted_size`.
  - Private helpers: `sized_convert`, `write_file_header`, `write_section_header`, `write_symbol`.
  - State: target ABI fields, source filename, owned output buffer, output size.
- Dependencies/configuration:
  - Requires `elfcpp.h`; forward-declares `Task` and `Stringpool_template`.
  - Copy/assignment are disabled privately to avoid accidental buffer ownership copying.
- Integration role: small façade exposing “raw file as ELF buffer” behavior to the rest of gold’s input handling.
- Risks:
  - Ownership transfer via `converted_data_leak` is manual and easy to misuse.
  - Class has no reset/reconvert logic; repeated `convert` calls on one instance would overwrite `data_` semantics only if caller manages lifecycle correctly.
- Study notes: the class is intentionally narrow: it does not parse ELF afterward, only manufactures a byte buffer that other code can consume as if it were a mapped ELF object.
