# Research: sources/cmake/Utilities/cmliblzma/liblzma/lz/lz_encoder.h

## Purpose
Defines the core match-finder and LZ-encoder data structures, helper macros, and inline utilities shared across LZ-based encoders.

## Important APIs/Data Structures
- `lzma_match`: length-distance pair type used by match finders.
- `lzma_mf`: large state structure for the sliding window, hash tables, sons array, positions, limits, flush state, and match-finder function pointers.
- `lzma_lz_options`: configuration for dictionary sizes, match-finder choice, search depth, and preset dictionary.
- `lzma_lz_encoder`: vtable for the LZ-family encoder implementation.
- Inline helpers such as `mf_get_hash_bytes`, `mf_ptr`, `mf_avail`, `mf_unencoded`, `mf_position`, `mf_skip`, and `mf_read`.
- Declarations for `lzma_lz_encoder_init()`, `lzma_lz_encoder_memusage()`, and the individual match-finder functions.

## Control Flow
Most logic here is inline and state-query oriented rather than full state-machine code. The helpers compute the amount of unprocessed or unencoded data, expose pointers into the sliding window, advance read-ahead during skips, and copy raw bytes back out for uncompressed LZMA2 chunks.

## Dependencies
Includes `common.h` and depends on shared macros/constants like `my_min` and `LZMA_SYNC_FLUSH`. The match-finder declarations correspond to implementations in `lz_encoder_mf.c`.

## Integration Points
Included by `lz_encoder.c`, `lz_encoder_mf.c`, and specific LZ-based encoder implementations. It is the central contract between the window-management shell, the match-finder backends, and the format-specific encoder logic.

## Risks
This header encodes many invariants in field semantics rather than runtime guards. Bugs involving `read_ahead`, `pending`, or cyclic-position accounting often manifest only when combined with flushes or huge dictionaries.

## Test/Build Signals
Build-time signals come from the presence or absence of match-finder feature macros. Runtime signals should stress every match-finder family and the helper-dependent uncompressed LZMA2 readback path.
