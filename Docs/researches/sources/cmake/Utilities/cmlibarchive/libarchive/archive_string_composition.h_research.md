# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_string_composition.h

## Purpose
This internal generated header supplies Unicode normalization lookup data for libarchive string handling. It packages precomputed canonical composition, decomposition eligibility, canonical combining class, and decomposition tables derived from Unicode 6.0 so runtime code can normalize pathnames and metadata without embedding generator logic in the library.

## Important APIs/Data Structures
- `struct unicode_composition_table { uint32_t cp1; uint32_t cp2; uint32_t nfc; }` models two-code-point to composed-code-point mappings used for NFC composition.
- `u_composition_table[]` is the main static composition table and is large enough that consumers are expected to binary-search or scan it rather than derive values algorithmically.
- `CANONICAL_CLASS_MIN`, `CANONICAL_CLASS_MAX`, `IS_DECOMPOSABLE_BLOCK(uc)`, and `CCC(uc)` are macros that let normalization code cheaply test whether a code point needs decomposition work and retrieve canonical combining classes.
- `u_decomposable_blocks[]`, `ccc_val`, related index tables, and `struct unicode_decomposition_table` hold the compressed decomposition/combining-class datasets that back those macros.

## Control Flow
The header itself has no executable control flow. Its role is to make normalization code data-driven: callers include the header, test a code point with `IS_DECOMPOSABLE_BLOCK`, retrieve ordering information with `CCC`, then consult the composition/decomposition tables while building normalized strings. Because the file is generated, control flow for maintaining the data lives outside the checked-in source in the referenced generator script.

## Dependencies
- Requires `__LIBARCHIVE_BUILD`; external consumers are explicitly rejected with `#error`.
- Depends on integer types such as `uint32_t` already being available through upstream libarchive headers/platform setup.
- The file comment ties it to `build/utils/gen_archive_string_composition_h.sh` and Unicode data from `UnicodeData.txt`.

## Integration Points
- Included by libarchive string normalization code rather than public API headers.
- Supports platform-neutral pathname canonicalization, especially around decomposed/composed Unicode forms encountered on filesystems like HFS+ and when comparing archive entry names.
- Its tables complement runtime string helpers in `archive_string` code rather than standing alone.

## Risks
- The header is Unicode-version pinned to 6.0.0; newer composition/decomposition rules will not be reflected until the generator is rerun and the generated output refreshed.
- Generated lookup data is large, so accidental manual edits are both brittle and hard to review.
- Consumers must use the macros carefully; out-of-range indexing is avoided only if callers respect the intended code-point bounds.

## Test/Build Signals
- The file advertises itself as generated, so build/release hygiene depends on the generator remaining reproducible.
- There are no local assertions or tests here; validation comes indirectly from normalization/pathname tests elsewhere in libarchive builds.
- The strict internal-only guard is a build signal that this header is not stable public surface area.
