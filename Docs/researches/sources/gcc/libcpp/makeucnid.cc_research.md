# Research: sources/gcc/libcpp/makeucnid.cc

## Purpose

`makeucnid.cc` is a standalone code generator that reads Unicode property tables and emits the `ucnid.h` data used by libcpp for identifier validity and normalization checks. Rather than participating in preprocessing at runtime, it is a build-time utility that compacts Unicode identifier eligibility, decomposition safety, combining classes, and contextual NFC checks into generated C tables and switch logic.

## Important APIs And Data Structures

- Global tables sized to all Unicode scalar values
  `flags[NUM_CODE_POINTS]`, `all_decomp[NUM_CODE_POINTS][2]`, `decomp[NUM_CODE_POINTS][2]`, and `combining_value[NUM_CODE_POINTS]`.
- Flag enum
  Language/version membership bits (`C99`, `CXX`, `N99`, `C11`, `N11`, `CXX23`, `NXX23`) plus normalization-related bits (`not_NFC`, `not_NFKC`, `maybe_not_NFC`).
- Input readers
  `read_ucnid`, `read_table`, `read_derived`, `read_derivedcore`.
- Output writers
  `write_table`, `write_context_switch`, `write_copyright`.
- Helpers
  `fail` for fatal parse/build errors and `char_id_valid` for identifier-character filtering during contextual NFC generation.

## Control Flow

`main` enforces a four-input command line, then processes the Unicode sources in a fixed order: `read_ucnid`, `read_table`, `read_derived`, and `read_derivedcore`. That order matters because later passes refine or extend earlier flag assignments. After loading data, the program emits a copyright header, a compressed `ucnrange` table, and a generated `check_nfc` switch.

`read_ucnid` parses the manually curated `ucnid.tab` file. Section headers such as `[C99]`, `[C11]`, and `[C99DIG]` select the bitmask that should be ORed into all subsequent code-point ranges until another section header appears. The routine validates hexadecimal ranges carefully and marks supported identifier code points.

`read_table` parses `UnicodeData.txt`. It records canonical combining classes, ignores compatibility decompositions, stores up to two-element canonical decompositions in `all_decomp`, and stores them in `decomp` only when both the original code point and every decomposition element are valid in at least one supported language version. This provides the later notion of "really safe" identifier characters.

`read_derived` scans `DerivedNormalizationProps.txt` for NFC/NFKC quick-check negatives and context-sensitive NFC cases, then marks those properties into `flags`. `read_derivedcore` scans `DerivedCoreProperties.txt` for `XID_Start` and `XID_Continue`, using them to add the C++23 identifier sets while distinguishing characters valid only as continuation (`NXX23`).

`write_table` compresses the per-code-point state into runs, emitting one row whenever language flags, decomposition safety, or combining class changes. `write_context_switch` then generates a large nested switch for the subset of context-dependent NFC cases relevant to C/C++ identifiers, using decomposition chains and combining-class ordering to decide which preceding characters invalidate NFC.

## Dependencies

- Standard C library only: `stdio.h`, `string.h`, `ctype.h`, `stdbool.h`, `stdlib.h`.
- Input file contract external to this source: `ucnid.tab`, `UnicodeData.txt`, `DerivedNormalizationProps.txt`, and `DerivedCoreProperties.txt`.
- Output contract external to this source: generated text is intended to become `ucnid.h`, which libcpp later compiles into the preprocessor.

## Integration Points

- Build systems invoke this program during regeneration of Unicode identifier tables.
- The emitted `ucnrange` table and `check_nfc` helper are consumed by libcpp code that validates universal character names and normalization properties in identifiers.
- The language-version bits connect build-time Unicode data to runtime language-mode decisions in the preprocessor.

## Risks

- The implementation uses very large global arrays over the full Unicode range. That is fine for a host-side generator, but it assumes build environments can tolerate the memory footprint.
- Parsing is intentionally strict and aborts on malformed inputs, unexpected formatting, oversized decompositions, or invalid ranges. Any upstream Unicode format drift can break regeneration.
- `write_context_switch` is computationally expensive and contains nested full-range scans; regeneration cost is acceptable at build time but would be unsuitable in runtime code.
- The decomposition logic only handles up to two-element canonical decompositions; the generator treats longer ones as fatal because the downstream compact model depends on that limit.

## Test/Build Signals

- The file is itself a build signal: it documents the exact regeneration command line in its header comment.
- Every input reader checks `ferror`, validates bounds against `MAX_CODE_POINT`, and aborts on parse anomalies through `fail`, so table regeneration should fail fast instead of silently producing broken Unicode metadata.
- Output is deterministic for a fixed set of Unicode input files, making generated `ucnid.h` suitable for checked-in regeneration diffs.
