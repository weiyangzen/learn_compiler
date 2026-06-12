# Research: sources/gcc/gcc/file-prefix-map.cc

## Purpose
`file-prefix-map.cc` implements filename prefix remapping for `-fmacro-prefix-map`, `-fdebug-prefix-map`, `-ffile-prefix-map`, and `-fprofile-prefix-map`. It lets GCC replace build-machine paths with reproducible or user-selected paths in macros, debug info, LTO/profile data, and related outputs.

## Important APIs/Data Structures
- `struct file_prefix_map`: linked-list node storing old/new prefixes, lengths, a canonicalization flag, and `next`.
- Static map heads: `macro_prefix_maps`, `debug_prefix_maps`, and `profile_prefix_maps`.
- `add_prefix_map`: parses `OLD=NEW`, optionally canonicalizes `OLD`, and prepends a map node.
- `remap_filename`: applies the first matching map and returns either the original filename or a GC-allocated replacement.
- Public adders: `add_macro_prefix_map`, `add_debug_prefix_map`, `add_file_prefix_map`, `add_profile_prefix_map`.
- Public remappers: `remap_macro_filename`, `remap_debug_filename`, and `remap_profile_filename`.

## Control Flow
Option handlers call one of the public adders. The internal parser uses the last `=` in the argument, reports an error if none exists, records the old and new prefixes, and snapshots `flag_canon_prefix_map` for the new entry. `-ffile-prefix-map` adds the same mapping to all three map lists.

When a filename is remapped, `remap_filename` scans the relevant list. Canonicalized maps lazily compute `lrealpath(filename)` unless the filename is a basename; noncanonical maps compare directly. On the first prefix match, the function allocates a new string with `ggc_alloc_atomic`, copies the replacement prefix plus original suffix, frees any temporary realpath, and returns the mapped name.

## Dependencies
- Includes `diagnostic.h` for `error`.
- Uses GCC allocation helpers `XNEW`, `xstrdup`, `xstrndup`, and `ggc_alloc_atomic`.
- Uses filename utilities `lrealpath`, `lbasename`, and `filename_ncmp`.
- Depends on the global option flag `flag_canon_prefix_map`.

## Integration Points
- Option parsing in `opts-global.cc` and C-family option handling add mappings.
- Macro paths are remapped by C/C++/Rust frontend and builtin `__FILE__` handling through `remap_macro_filename`.
- Debug paths are remapped by DWARF/VMS debug output, tree printing, and LTO streaming through `remap_debug_filename`.
- Profile path remapping is exposed through `remap_profile_filename`.
- `opts.cc` producer-string handling must ignore new `-f*-prefix-map` options if additional variants are added.

## Risks
- First-match behavior depends on insertion order; because new mappings are prepended, later options take precedence.
- Canonicalization allocates real paths and must free temporaries on every exit path.
- Matching is a raw prefix comparison, so callers must provide old prefixes with the exact intended directory boundary semantics.
- `strrchr` intentionally uses the last `=`, which supports `=` in the old prefix but can surprise users expecting first-`=` parsing.
- Remapped strings are GC-allocated, so the API is not suitable for contexts expecting `free`-owned memory.

## Test/Build Signals
- Build signals include successful option parsing and linkage for all public add/remap functions.
- Functional tests should cover invalid arguments, last-`=` parsing, precedence between multiple mappings, basename handling, canonicalized and noncanonical remapping, and `-ffile-prefix-map` applying to all map classes.
- Reproducible-build tests should verify that absolute build paths disappear from macros, debug info, and profile outputs.
