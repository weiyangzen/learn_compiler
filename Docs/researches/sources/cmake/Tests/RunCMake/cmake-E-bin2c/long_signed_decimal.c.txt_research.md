# Research: sources/cmake/Tests/RunCMake/cmake-E-bin2c/long_signed_decimal.c.txt

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3dc115fc8a74_0001: lines 1-1619
- chunk_50140e5fa65f_0002: lines 1620-2048

## Synthesized Findings

### chunk_3dc115fc8a74_0001 lines 1-1619

# Chunk Research: chunk_3dc115fc8a74_0001

Source path: `sources/cmake/Tests/RunCMake/cmake-E-bin2c/long_signed_decimal.c.txt`
Line range: 1-1619

## Overview

This chunk is the first 1,619 lines of `long_signed_decimal.c.txt`. The visible content is entirely comma-separated signed decimal byte literals in the range `-128` through `127`. There are no C declarations, function definitions, includes, macros, comments, braces, or semicolons in the requested range.

The full file has 2,048 lines, so this chunk is a prefix of a larger generated-output fixture. Every visible line contains 32 decimal values, making this chunk represent 51,808 sequential byte-sized values when interpreted as the output of `cmake -E bin2c --signed --decimal`.

## APIs

No APIs are defined or called directly in this chunk.

The visible API contract is textual fixture format rather than executable source behavior:

- Each element is rendered as a signed decimal integer, not hexadecimal.
- Values use signed-byte interpretation, so bytes `0x80` through `0xFF` appear as `-128` through `-1`.
- Values are comma-separated and aligned with whitespace padding.
- The chunk starts immediately with data at line 1; no array name, size name, type declaration, or wrapper template is visible.
- Line 1619 ends with a trailing comma because the list continues in the next chunk.

The surrounding CMake test invokes this fixture through `RunCMakeTest.cmake` as `run_bin2c(long_signed_decimal long --signed --decimal)`, which means the expected producer is the `cmake -E bin2c` command operating on the generated `long.bin` input.

## Control Flow

There is no executable control flow in the chunk. The content is a linear data stream with no branches, loops, labels, function calls, preprocessor conditionals, or control-transfer constructs.

The only ordering semantics are positional: line 1 is the first group of expected output bytes, and line 1619 is followed by line 1620 in the same file. Any consumer comparing this fixture must preserve exact element order.

## State

This chunk contributes static expected-output state for the CMake `bin2c` test suite.

Observed state properties:

- The chunk contains 51,808 signed decimal literals.
- The observed numeric range is complete for signed bytes: minimum `-128`, maximum `127`.
- Boundary values are present, including `0`, `-128`, and `127`.
- Line wrapping is stable at 32 values per line.
- The first values are `-121, -103, -89, 106, 58, 67, ...`, matching the signed conversion of the corresponding unsigned `long_decimal.c.txt` prefix.
- The requested range ends mid-fixture at line 1619 with the visible tail `..., -10, 72, -104, 64, 27, 19,`; the next line belongs to a later chunk.

Because this is an expected-output text fixture, whitespace, commas, sign rendering, and line breaks are part of the state under test. `run_bin2c.cmake` compares generated output against this file with `cmake -E compare_files --ignore-eol`, so line ending differences may be tolerated, but other formatting differences are significant.

## Dependencies

This chunk depends on the surrounding CMake test harness for meaning:

- `RunCMakeTest.cmake` defines `run_bin2c(...)` cases and specifically maps the `long_signed_decimal` test to `long.bin` with `--signed --decimal`.
- `run_bin2c.cmake` runs several input/output mode variants of `cmake -E bin2c` and compares each output to `long_signed_decimal.c.txt`.
- `generate_binaries.cmake` verifies long fixture hashes and generates the `long.bin` binary input used by the test.
- `hashes.cmake` supplies expected hashes used to detect manual edits to long generated fixtures.
- `generate_files.sh` is referenced by the harness as the intended regeneration path if a long fixture changes.

No local source symbols, headers, functions, or classes are referenced inside the chunk itself.

## Risks

- This file is a byte-for-byte expected fixture; changing alignment, decimal width, signs, commas, or wrapping can break tests even if the numeric byte sequence is equivalent.
- Treating the data as unsigned decimal would be incorrect for this fixture because `--signed` intentionally maps byte values above `127` into negative literals.
- Treating this chunk as a standalone C source file would be misleading; it is only a list fragment with no visible declaration or terminator.
- Off-by-one errors are easy in chunked analysis because the requested range is a prefix ending mid-stream, not at a semantic boundary.
- The trailing comma at line 1619 is required for continuation into line 1620; removing it would corrupt the combined fixture.
- Manual edits are guarded by long-file hash checks, so fixture updates should go through the generator path rather than ad hoc modification.

## Unresolved Cross-Chunk References

- Lines 1620-2048 contain the rest of the same signed decimal byte stream and are required to reconstruct the full expected output.
- The full file has no visible wrapper in this chunk, but whether any external test treats this text as a raw initializer fragment versus a complete generated output is resolved only by the harness and other chunks.
- The exact original `long.bin` contents and generator algorithm are not visible in this chunk.
- Any relationship to companion fixtures such as `long.c.txt`, `long_signed.c.txt`, and `long_decimal.c.txt` is inferable from naming and harness arguments, but full cross-fixture validation is outside this chunk.


### chunk_50140e5fa65f_0002 lines 1620-2048

# Chunk Research: chunk_50140e5fa65f_0002

Source path: `sources/cmake/Tests/RunCMake/cmake-E-bin2c/long_signed_decimal.c.txt`
Line range: 1620-2048

## Overview

This chunk is the final 429 lines of `long_signed_decimal.c.txt`. The visible content is entirely comma-separated signed decimal byte literals in the range `-128` through `127`. No C declarations, functions, macros, comments, includes, braces, or terminating semicolon are visible in this range.

The file has exactly 2048 lines, so this chunk reaches end-of-file. The requested range contains 13,728 numeric literals. It is the tail of a larger 65,536-element expected-output fixture for the CMake `cmake -E bin2c` tests.

## APIs

No APIs are defined or called in this chunk.

The visible API surface is only the data format expected by the surrounding test harness:

- Signed decimal integer literals, not hexadecimal literals or unsigned decimal byte values.
- Comma separators between all adjacent values.
- Aligned whitespace padding around shorter values.
- Values constrained to signed 8-bit byte spelling from `-128` to `127`.
- The final line ends with the last literal and has no trailing comma visible at end-of-file.

The consuming C context is outside this fixture fragment. In `verify_long_variants.c`, this file is included inside `char const long_signed_decimal[] = { ... };`, so each literal is intended to initialize one signed-char-compatible byte value.

## Control Flow

There is no executable control flow in this chunk. It contains no branches, loops, labels, function bodies, preprocessor conditionals, or calls.

The only sequencing is positional data order: line 1620 continues directly after line 1619, and line 2048 is the final data line of the file. Consumers compare or compile the entire contiguous literal stream, so this chunk's control relevance is limited to preserving byte order across the previous chunk boundary and at EOF.

## State

The chunk contributes static initializer data only. If included in the verifier array, every literal contributes one element to `long_signed_decimal`.

Mechanical properties of this line range:

- Literal count: 13,728.
- Minimum value: `-128`.
- Maximum value: `127`.
- Zero literals: 55.
- Negative literals: 6,832.
- Positive literals: 6,841.
- Comma count: 13,727, meaning every adjacent literal in this chunk is comma-separated and the final literal has no trailing comma.

The final visible sequence on line 2048 ends with `..., -7,-108, 113, -80,-118,   5`. There is no visible `};` because this `.txt` file is an include fragment, not standalone C source.

## Dependencies

This chunk depends on earlier lines of the same file for the start of the initializer fragment and for the first 51,808 literals of the 65,536-element stream.

The immediate C consumer is `sources/cmake/Tests/RunCMake/cmake-E-bin2c/verify_long_variants.c`, which includes `long_signed_decimal.c.txt` inside `char const long_signed_decimal[]` and compares it with the unsigned, signed, and decimal long variants using `memcmp`.

The test driver dependency is `sources/cmake/Tests/RunCMake/cmake-E-bin2c/run_bin2c.cmake`, which runs `cmake -E bin2c` variants and compares generated output against this expected file with `cmake -E compare_files --ignore-eol`. That makes comma placement, numeric spelling, whitespace alignment, and EOF formatting part of the fixture contract.

Related fixture files in the same directory include `long.c.txt`, `long_signed.c.txt`, and `long_decimal.c.txt`; together they validate equivalent binary content rendered through different signedness and base-format options.

## Risks

- Off-by-one and truncation risks are high because this is the tail of a large generated literal stream and EOF immediately follows line 2048.
- Removing or adding a comma at the end would change the expected text and may also affect whether the include fragment works as a C initializer.
- Rewrapping lines, normalizing spaces, or changing numeric spelling could fail byte-for-byte fixture comparison even if the represented byte values are unchanged.
- Treating this as unsigned decimal data would be incorrect: negative values encode bytes whose high bit is set under the signed output mode.
- Treating this file as standalone C source would be incorrect because the enclosing array declaration and closing `};` live in the consumer, not in the `.txt` fixture.
- Since `char` signedness is implementation-defined in C, semantic comparison depends on the test's `memcmp` of byte representations rather than numeric promotion of `char` values. The fixture is designed around generated textual initialization that should reconstruct the same byte sequence.

## Unresolved Cross-Chunk References

- The exact generator options that produced this fixture are outside the requested range; only the resulting signed decimal data is visible here.
- The start of the numeric stream and any chunk-boundary comma before line 1620 must be validated against earlier chunks.
- The original binary input that produced the 65,536 literals is not visible in this chunk.
- Any rationale for the particular byte sequence belongs to the generator or fixture setup files, not to lines 1620-2048.

