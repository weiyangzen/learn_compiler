# Research: sources/binutils-gdb/include/mach-o/unwind.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/mach-o/unwind.h`
- Purpose: constants and on-disk layouts for Mach-O compact unwind data in objects and final images.
- Important symbols/config: common encoding bits (`HAS_LSDA`, personality fields), x86/x86-64/arm64 encoding modes and register encodings, object entry structs `mach_o_compact_unwind_{32,64}`, image-side `mach_o_unwind_info_header`, index entries, and second-level page formats including compressed-entry extract macros.
- Dependencies/integration: used by BFD to parse `__compact_unwind` and `__unwind_info`; tied to CPU-specific unwind encoding semantics rather than DWARF CFI alone.
- Risks: these are packed bitfield protocols encoded in plain integers, so decoding mistakes are easy; CPU-specific mode constants differ subtly across x86, x86-64, and arm64.
- Study notes: start with the object-file entries, then the image header/index/page hierarchy. The regular vs compressed second-level page split is the key structural concept.
