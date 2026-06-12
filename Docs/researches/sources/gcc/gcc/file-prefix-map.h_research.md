# Research: sources/gcc/gcc/file-prefix-map.h

## Purpose
`file-prefix-map.h` declares the public interface for GCC filename prefix remapping options. It exposes adders for option processing and remappers for subsystems that embed filenames in generated output.

## Important APIs/Data Structures
- Adders: `add_macro_prefix_map`, `add_debug_prefix_map`, `add_file_prefix_map`, and `add_profile_prefix_map`.
- Global option declaration: `extern bool flag_canon_prefix_map`.
- Remappers: `remap_macro_filename`, `remap_debug_filename`, and `remap_profile_filename`.
- The concrete map node structure is private to `file-prefix-map.cc`.

## Control Flow
This header has no implementation flow. Option-processing code registers mappings through the adders, while code that is about to emit a filename calls the remapper corresponding to the output kind. `add_file_prefix_map` is the broad registration hook for `-ffile-prefix-map`.

## Dependencies
- Implemented by `file-prefix-map.cc`.
- Requires a visible `bool` declaration and GCC option state for `flag_canon_prefix_map`.
- Consumers depend on the returned `const char *` being either the input pointer or GC-managed storage.

## Integration Points
- Included by frontends and output code that need macro, debug, LTO, tree-printing, VMS debug, or profile filename remapping.
- Option handlers include this header to populate remapping lists from command-line arguments.
- Provides a small stable interface while keeping allocation and linked-list details private.

## Risks
- Callers must choose the correct remapper for the output channel; using the debug remapper for macro text, for example, would not reflect user option intent.
- The header exposes `flag_canon_prefix_map`, so option-state lifetime and initialization order matter.
- No reset API is declared; maps are effectively process/global compiler state.

## Test/Build Signals
- Header compatibility is checked by all consumers compiling against these declarations.
- Integration tests should verify command-line option handling reaches the adders and output sites call the right remapper.
