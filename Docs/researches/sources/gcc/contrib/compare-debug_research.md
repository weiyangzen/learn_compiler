# Research: sources/gcc/contrib/compare-debug

## Purpose
Compares two object files while tolerating expected differences caused by debug info, `.comment` metadata, `.eh_frame`, and LTO sections. It is intended to support GCC compare-debug style validation where codegen should match after stripping debug-related noise.

## Important APIs/data structures
- Optional `-p|--preserve` flag controlling whether temporary stripped files are deleted.
- Generated suffixes `suf1`, `suf2`, and sometimes `suf3`, `suf4` to avoid overwriting existing side files.
- Helper `remove_comment()` which enumerates `.comment*` sections and strips them with `objcopy`.
- Final optional `.gkd` side-file comparison based on basename globbing.

## Control flow
The script validates exactly two input files, creates stripped copies, and compares them. On Darwin it uses `ld -S -r -no_uuid`; elsewhere it copies and `strip`s each file. If the first comparison fails, it first tries removing `.comment` sections when supported and compares again.

If mismatch remains, it probes for an available section-header tool (`objdump`, `readelf`, or `eu-readelf`) and checks for `.eh_frame` or `.gnu.lto_` sections. When those sections may explain the difference, it strips `.eh_frame`, relocation variants, and discovered LTO sections from both files using `objcopy` or `strip`, then re-compares. After object-file comparison it optionally compares paired `.gkd` dump files if a unique glob match exists for either basename.

## Dependencies
- POSIX shell, `cp`, `cmp`, `strip`, `objcopy`, `objdump` or `readelf`/`eu-readelf`, `sed`, `sort`, `mv`.
- Platform-specific reliance on `ld` behavior on Darwin.

## Integration points
- Used by GCC compare-debug or bootstrap validation workflows to determine whether two builds differ only in ignorable metadata.
- The `.gkd` comparison extends the check beyond object bytes to related dump artifacts when present.

## Risks
- Section-removal heuristics are platform- and binutils-capability-sensitive.
- Temporary side files are created next to the inputs and rely on traps for cleanup.
- If multiple `.gkd` files match a basename, the script silently disables that part of the comparison.

## Test/build signals
- Exit status `0` means the files are equal after all permitted normalizations.
- Diagnostic stderr such as `stripping off .eh_frame and LTO sections, then retrying` indicates the fallback path was needed.
- `--preserve` is useful when debugging why normalized comparisons still fail.
