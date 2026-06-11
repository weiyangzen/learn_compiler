# Research: sources/binutils-gdb/bfd/elf32-avr.h

Source group: `group-000101-19ab66a2e2c7`
Grouped report: `Docs/researches/groups/group-000101-19ab66a2e2c7_research.md`

## `sources/binutils-gdb/bfd/elf32-avr.h`
- Purpose: header for AVR ELF backend/linker coordination plus the in-memory model for `.avr.prop` property records used during relaxation.
- Important symbols/configuration: exported linker hooks are `elf32_avr_setup_params`, `elf32_avr_setup_section_lists`, `elf32_avr_size_stubs`, and `elf32_avr_build_stubs`; format constants are `AVR_PROPERTY_RECORD_SECTION_NAME`, `AVR_PROPERTY_RECORDS_VERSION`, and `AVR_PROPERTY_SECTION_HEADER_SIZE`.
- Data model: `struct avr_property_record` attaches a record to a target `section` and `offset`, with record kinds `RECORD_ORG`, `RECORD_ORG_AND_FILL`, `RECORD_ALIGN`, `RECORD_ALIGN_AND_FILL`; union payload carries fill bytes, alignment power, and `preceding_deleted`, which relaxation uses to decide when alignment directives can move backward.
- Supporting container: `struct avr_property_record_list` stores section header metadata, source section pointer, count, and the contiguous record array returned by the parser.
- Dependencies: depends on BFD core types like `bfd`, `asection`, `bfd_vma`, `bfd_byte`, and `bfd_link_info`; implementation is in `elf32-avr.c`.
- Integration role: serves both as the ld-facing API surface for AVR stub/relaxation orchestration and as the shared schema definition for `.avr.prop` records across parser and relaxation logic.
- Risks: record layout/versioning is manually maintained; changing enum values or header constants would directly affect binary interpretation of `.avr.prop`. The `preceding_deleted` field is runtime-only state embedded in the same structure as parsed data, so callers must distinguish file format from in-memory augmentation.
- Study notes: this file is small but important because it defines the ABI-like contract for AVR linker relaxation metadata and the public functions the linker backend must call.
