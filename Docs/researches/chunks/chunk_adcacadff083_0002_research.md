# Chunk Research: chunk_adcacadff083_0002

Source path: `sources/cmake/Tests/RunCMake/cmake-E-bin2c/long.c.txt`
Line range: 1353-2048

## Scope

This chunk is the final 696 lines of `long.c.txt`, a generated expected-output fixture for the `cmake -E bin2c` RunCMake tests. The file is not a standalone C source file: it is a raw C initializer fragment containing comma-separated hexadecimal byte literals. The enclosing array declarations live in consumers such as `generate_binary.cpp` and `verify_long_variants.c`, which include this file between `{` and `}`.

Each line in this range contains 32 byte literals. The chunk therefore covers 22,272 bytes. Because the full file has 2,048 lines at 32 bytes per line, this chunk covers byte offsets 43,264 through 65,535 of the 65,536-byte fixture. Lines 1353-2047 retain the normal trailing comma emitted for non-final lines; line 2048 is the final line of the file and intentionally has no trailing comma.

## APIs And Data Surface

No functions, classes, macros, or exported symbols are declared in this chunk. Its effective API is its textual contract as a C array initializer fragment:

- Values are emitted as unsigned hexadecimal byte constants in `0xNN` form.
- Values are uppercase and formatted with comma separators.
- The fixture uses 32 bytes per line, matching the generator's `od -w32` formatting.
- The final literal in the file is not followed by a comma unless a caller requests `--trailing-comma` for other fixtures.

Consumers provide the actual C/C++ declarations. `generate_binary.cpp` wraps `#include "long.c.txt"` in `static unsigned char const long_contents[] = { ... };` and writes the resulting bytes for the `long` binary fixture. `verify_long_variants.c` wraps the same include in `unsigned char const long_unsigned[] = { ... };` and compares it with signed and decimal-format variants.

## Control Flow

There is no executable control flow in the chunk itself. Its behavior is realized only when a compiler preprocesses a consumer source:

1. A consumer opens an array initializer.
2. The preprocessor expands `#include "long.c.txt"` into this literal sequence plus the previous chunk's sequence.
3. The compiler builds a static byte array with the exact bytes represented by the literals.
4. Test executables or CMake scripts use the complete array or compare generated output against this expected text.

In the broader test harness, `run_bin2c.cmake` invokes `${CMAKE_COMMAND} -E bin2c` across several stdin/stdout/input-file/output-file combinations, then compares generated output to `long.c.txt` with `cmake -E compare_files --ignore-eol`. This chunk participates in those comparisons as the EOF portion of the expected output.

## State And Invariants

The chunk is immutable fixture state, not runtime state. Important invariants visible here are:

- The range is a continuous continuation of the initializer fragment from earlier lines.
- It ends the file at line 2048, so downstream tooling depends on EOF immediately after the final byte line.
- The no-trailing-comma EOF convention is significant because the fixture represents default `bin2c` output, not `--trailing-comma` output.
- The byte count implied by the line structure must remain 65,536 bytes for the full file; this chunk accounts for the final 22,272 bytes.
- Any edit changes both the generated binary content and the fixture text hash expectations.

## Dependencies

Generation dependency:

- `generate_files.sh` creates `long.c.txt` using deterministic Python random bytes: `random.Random(12345).randbytes(65536)`.
- The `bin2c` shell function formats those bytes through `od -vtx1 -Anone -w32`, uppercases hex output, prefixes bytes with `0x`, inserts commas, and removes the final trailing comma.

Validation dependencies:

- `hashes.cmake` records expected hashes for the generated fixtures.
- `generate_binaries.cmake` calls `verify_long_c(long.c.txt ...)` and fails if the fixture hash does not match the recorded LF or CRLF hash.
- `run_bin2c.cmake` compares actual `cmake -E bin2c` output against this fixture.
- `verify_long_variants.c` compares `long.c.txt` content against signed and decimal variants generated from the same deterministic byte stream.
- `generate_binary.cpp` includes this fixture to recreate the `long` binary input used by the test suite.

## Risks

Manual edits are high risk. The file is generated, hash-checked, included by C/C++ code, and compared textually by tests. A single literal change, comma change, line wrapping change, case change, or EOF newline/trailing-comma change can break hash verification, binary equivalence, or expected-output comparisons.

The chunk has no declaration context of its own. Parsing it as a complete C file would fail or misrepresent its purpose. Any analysis or tooling must account for the include-based usage pattern.

Because this chunk contains the final file line, EOF formatting is more sensitive here than in earlier chunks. Regenerating with a different formatter width, random seed, locale-sensitive tooling, or `--trailing-comma` semantics would alter this region and invalidate tests.

## Unresolved Cross-Chunk References

- The opening declaration context is outside this file and appears in consumer sources, not in earlier lines of `long.c.txt`.
- Lines 1-1352 provide the first 43,264 bytes of the same initializer and are required to reconstruct the complete 65,536-byte array.
- Companion fixtures `long_signed.c.txt`, `long_decimal.c.txt`, and `long_signed_decimal.c.txt` are not in this chunk but must remain byte-equivalent at runtime according to `verify_long_variants.c`.
- The authoritative expected hashes are stored separately in `hashes.cmake`; this chunk alone cannot confirm whether the checked-in file matches those hashes.
