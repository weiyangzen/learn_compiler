# Research: sources/binutils-gdb/gold/binary.cc

Source group: `group-000430-0f0e2c618fd7`
Grouped report: `Docs/researches/groups/group-000430-0f0e2c618fd7_research.md`

## `sources/binutils-gdb/gold/binary.cc`
- Purpose: converts an arbitrary binary input file into an in-memory synthetic ELF relocatable object so the linker can treat raw blobs like ordinary input.
- Important symbols:
  - `Binary_to_elf::convert`: runtime dispatch to sized/endian-specific template instantiations based on requested output ABI.
  - `Binary_to_elf::sized_convert<size,big_endian>`: opens the input file, reads its bytes, builds ELF metadata, creates `.data`, `.symtab`, `.strtab`, `.shstrtab`, and emits `_binary_<name>_{start,end,size}` symbols.
  - `write_file_header`, `write_section_header`, `write_symbol`: low-level ELF structure encoders using `elfcpp::*_write`.
- Dependencies/configuration:
  - Uses `File_read` for file mapping, `Stringpool` for `.strtab`/`.shstrtab`, `safe-ctype.h` for filename mangling, and compile-time `HAVE_TARGET_*` guards for supported ABIs.
  - Alignment is hardcoded to word size (`4` for 32-bit, `8` for 64-bit) for section contents and symbol table layout.
- Integration role: bridges raw binary inputs into the normal object ingestion pipeline by fabricating a minimal ET_REL container instead of teaching later linker stages about a non-ELF format.
- Risks:
  - Symbol name mangling simply replaces non-alphanumerics with `_`; distinct filenames can collide after mangling.
  - No bounds/overflow checks around total `output_size` accumulation are visible here.
  - `write_symbol` uses `typename elfcpp::Elf_types<32>::Elf_WXword` for `st_size` even in 64-bit instantiations; likely intentional typedef compatibility, but worth confirming.
- Study notes: section 1 is deliberately named `.data`, writable, and alignment 1 to match GNU linker behavior and linker script expectations.
