# Research: sources/binutils-gdb/include/vms/dsc.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/vms/dsc.h`
- Purpose: Alpha VMS descriptor type/class constants and layout structs.
- Important symbols: large `DSC__K_DTYPE_*` and `DSC__K_CLASS_*` constant sets; common descriptor structs `vms_dsc`, `vms_dsc64`, plus specialized NCA and UBS layouts.
- Integration role: lets BFD/VMS consumers parse VMS scalar/string/array/bit descriptors exactly as encoded on disk or in debug data.
- Risks/study notes: descriptor taxonomy is large and historical; only a few concrete layouts are given, so many class/type combinations still require external semantic knowledge.
