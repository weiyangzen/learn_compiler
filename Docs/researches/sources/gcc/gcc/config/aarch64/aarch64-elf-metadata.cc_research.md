# Research: sources/gcc/gcc/config/aarch64/aarch64-elf-metadata.cc

## Purpose
This file implements AArch64 ELF metadata emission for GNU property notes. It provides the concrete behavior behind `section_note_gnu_property`, allowing the backend to accumulate BTI, PAC, and GCS feature bits and then emit a correctly formatted `.note.gnu.property` section into assembly output.

## Important APIs/Data Structures
The main class is `aarch64::section_note_gnu_property`, with methods `bti_enabled()`, `pac_enabled()`, `gcs_enabled()`, and `write()`. Internal constants define `GNU_PROPERTY_AARCH64_FEATURE_1_AND` and the individual feature bit masks. A local helper `gnu_property_features_to_string()` exists only for `flag_debug_asm` comments.

## Control Flow
Construction initializes `m_feature_1_and` to zero. The enable methods OR feature bits into that field. `write()` is the only substantial path: if no bits are set it emits nothing; otherwise it switches to `.note.gnu.property`, emits the PT_NOTE header fields, writes the `"GNU"` owner name, serializes the AArch64 feature property tuple, optionally appends human-readable comments in debug assembly mode, and pads the section to pointer-size alignment.

## Dependencies
The file depends on backend assembly emission helpers such as `switch_to_section`, `get_section`, `assemble_align`, `assemble_integer`, `assemble_string`, `integer_asm_op`, and `fprint_whex`. It also uses global state like `asm_out_file`, `flag_debug_asm`, and target constants derived from pointer size.

## Integration Points
This implementation is the runtime half of `aarch64-elf-metadata.h`. It integrates with final assembly emission for ELF targets and complements the AEABI metadata templates in the header by handling GNU property notes specifically.

## Risks
Metadata formats are externally consumed by linkers and loaders, so field-size or alignment mistakes are high-impact. Because the file emits raw note structure manually, regressions are more likely to be format bugs than type errors. The debug-comment path is lower risk, but still needs to stay synchronized with the emitted feature masks.

## Test/Build Signals
Compilation verifies access to backend assembly helpers. Functional validation should inspect generated assembly and object notes for BTI/PAC/GCS-enabled builds, ideally with `readelf --notes` or equivalent target tests. `-dA` output is also a useful signal because the file emits descriptive comments in debug assembly mode.
