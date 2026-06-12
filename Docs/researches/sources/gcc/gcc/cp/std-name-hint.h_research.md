# Research: sources/gcc/gcc/cp/std-name-hint.h

## Purpose

This header is gperf-generated C++ code that implements the runtime lookup for standard-library name hints declared in `std-name-hint.gperf`. It provides a fast mapping from a `std::` member name suffix to a `std_name_hint` record containing the symbol name, defining header, and minimum dialect. In practice, this is the executable side of GCC’s standard-name hint facility used by `get_std_name_hint` consumers.

The file is designed for inclusion into GCC front-end code rather than standalone use. Its first-line banner records the exact generator invocation, making it both an artifact and a reproducibility trace for the build.

## Important APIs/Data Structures

The header exposes two key types:

```c++
struct std_name_hint
{
  const char *name;
  const char *header;
  enum cxx_dialect min_dialect;
};
```

and:

```c++
class std_name_hint_lookup
{
private:
  static inline unsigned int hash (const char *str, size_t len);
public:
  static const struct std_name_hint *find (const char *str, size_t len);
};
```

Important generated tables and constants:

- `asso_values[]`: character-association weights used by the perfect-hash function.
- `wordlist[]`: the flattened array of `std_name_hint` records, with 486 total keywords.
- `lookup[]`: a dense dispatch table indexed by hash value.
- Search bounds: `MIN_WORD_LENGTH = 2`, `MAX_WORD_LENGTH = 39`, `MIN_HASH_VALUE = 7`, `MAX_HASH_VALUE = 2086`.

The `lookup[]` table uses both direct indices and negative sentinel values. Non-negative values are direct `wordlist` indices. Values less than `-TOTAL_KEYWORDS` signal a collision bucket encoded through offsets into the tail of `wordlist`.

## Control Flow

The runtime path through `find` is compact and performance-oriented:

1. Reject strings whose length is outside the generated min/max bounds.
2. Compute `key = hash(str, len)`.
3. Reject keys above `MAX_HASH_VALUE`.
4. Read `index = lookup[key]`.
5. If `index >= 0`, compare the candidate `wordlist[index].name` against the input and return that record on match.
6. If `index < -TOTAL_KEYWORDS`, treat the slot as a collision bucket:
   - Compute `offset = -1 - TOTAL_KEYWORDS - index`.
   - Use `lookup[offset]` and `lookup[offset + 1]` to recover the bucket range.
   - Walk the corresponding `wordlist` slice linearly until a string match is found.
7. Return `0` if no record matches.

The generated `hash` function is also optimized. It starts from `len`, then conditionally adds association values from `str[10]`, `str[6]`, `str[1] + 1`, `str[0]`, and the last character `str[len - 1]`. The switch-based structure avoids reading unavailable indices for short inputs.

String validation is a two-stage check: compare the first character directly, then call `strcmp(str + 1, s + 1)`. That reduces some unnecessary full comparisons while keeping correctness simple.

## Dependencies

Dependencies visible in the header include:

- gperf 3.1, which generated the file and chose the table layout.
- `std-name-hint.gperf`, referenced by `#line` markers and by the banner command line.
- GCC’s `enum cxx_dialect`, required by `std_name_hint`.
- C/C++ runtime definitions for `size_t` and `strcmp`, which are assumed to be available through surrounding includes in the translation unit that uses this header.
- An ISO-646-compatible execution character set. The file emits a compile-time `#error` if that assumption is violated.

## Integration Points

This header is the generated implementation behind the standard-name hint feature. Likely consumer responsibilities can be inferred from the API:

- Provide the unqualified suffix within `std::`, for example `format`, `chrono::days`, or `ranges::swap`.
- Pass the exact byte length alongside the string.
- Interpret a non-null return as metadata for diagnostics, especially the suggested header include and dialect availability.

The embedded `#line` directives keep diagnostics and generated-source tracing anchored to `std-name-hint.gperf`, which helps maintainers debug or regenerate the underlying dataset rather than editing this file directly.

## Risks

- This file is generated; manual edits are brittle and will likely be replaced the next time gperf runs.
- The character-set guard means portability depends on an ASCII-compatible execution environment.
- The implementation assumes callers provide a valid pointer and accurate `len`. Because it indexes `str[len - 1]`, a bogus zero length would be unsafe if the earlier length guard were bypassed or modified.
- Collision handling is correct but less obvious than the direct-hit path; if the table format changes, maintainers could misread the negative-index encoding.
- The header depends on external includes for `size_t` and `strcmp`. In isolation it is not self-sufficient.
- Since the data set includes late-standard entries such as `cxx26`, consumer code must still enforce dialect policy using `min_dialect`; the lookup itself does not filter by active language mode.

## Test/Build Signals

The file exposes several strong build signals:

- The banner records the exact generator command: `gperf -o -C -E -k '1,2,7,11,$' -D -N find -L C++ --output-file std-name-hint.h std-name-hint.gperf`.
- The compile-time character-set assertion will fail loudly on unsupported targets.
- The generated constants document the expected scale of the table: 486 keywords and a maximum hash value of 2086.
- The presence of collision buckets in `lookup[]` means tests should cover both direct-hit and bucketed-match cases, not only single-entry hashes.
- Since the header returns raw pointers into static data, no allocation or ownership behavior needs testing; correctness is about match/no-match behavior, header mapping, and dialect metadata integrity.
