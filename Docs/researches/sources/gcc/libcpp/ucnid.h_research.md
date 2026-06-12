# Research: sources/gcc/libcpp/ucnid.h

## Purpose

`sources/gcc/libcpp/ucnid.h` is a generated libcpp data header that encodes Unicode identifier and normalization policy for GCC's preprocessor. Its primary role is to provide:

- A dense `ucnranges[]` table describing which Unicode code point ranges are accepted for identifiers under different language standards and normalization constraints.
- A `check_nfc` helper that rejects specific code point sequences that would violate the normalization expectations GCC imposes for identifiers.

The file is not a standalone module. It is intended to be included by libcpp code that already defines the surrounding structs, flag macros, types, and diagnostics APIs.

## Important APIs/Data Structures

### `static const struct ucnrange ucnranges[]`

This is the dominant artifact in the file. Each element is a compact range descriptor:

- The first field is a bitmask composed from feature and policy flags such as `C99`, `C11`, `CXX`, `CXX23`, `N11`, `NXX23`, `CID`, `NFC`, `NKC`, and `CTX`.
- The second field appears to be a canonical combining class or similar normalization-related numeric property. Most spacing characters use `0`; combining marks carry values such as `230`, `220`, `202`, or `1`.
- The third field is the inclusive upper bound of the range.

The table is organized as alternating allowed/disallowed spans by upper endpoint rather than as explicit `[start, end]` tuples. Consumers therefore need prior state or sequential interpretation logic from the including source file to reconstruct contiguous ranges.

The bit flags indicate more than simple acceptance:

- Language-standard gates: `C99`, `C11`, `CXX`, `CXX23`
- Normalization-era or annex gates: `N11`, `NXX23`
- Identifier participation: `CID`
- Normalization properties: `NFC`, `NKC`
- Context-sensitive handling: `CTX`

### `static bool check_nfc (cpp_reader *pfile, cppchar_t c, cppchar_t p)`

This is the only function defined in the header. It is a generated decision table for normalization validation:

- `c` is the current code point being examined.
- `p` is the preceding code point in the identifier stream.
- The function returns `false` for known disallowed predecessor/current combinations that would represent non-normalized sequences.
- It returns `true` when the pair is acceptable or when listed non-NFC cases are explicitly noted as irrelevant to C/C++.
- In the default case, it emits an internal compiler error diagnostic with `cpp_error (pfile, CPP_DL_ICE, "Character %x might not be NFKC", c)` and returns `true`.

This API assumes the caller has already narrowed execution to code points requiring contextual NFC checks.

## Control Flow

The header itself contains almost no dynamic control flow outside `check_nfc`.

### Table-driven identifier policy

The first ~2900 lines are pure data initialization. Control flow is deferred to whichever libcpp source includes the file and iterates through `ucnranges[]`. The expected consumer pattern is:

1. Walk the table in order of increasing Unicode upper bound.
2. Determine which descriptor covers a candidate code point.
3. Read the bitmask to decide whether the code point is permitted for the active language mode and whether extra normalization/context rules apply.
4. Use the numeric property field for normalization-ordering logic when combining marks are involved.

### `check_nfc`

`check_nfc` is one large `switch (c)` statement. For each interesting code point:

1. Dispatch on the current code point.
2. Run a nested `switch (p)` over predecessor code points.
3. Return `false` for disallowed compositions.
4. Return `true` for allowed or irrelevant cases.

The function is essentially a precomputed exception table for normalization rather than an algorithmic NFC implementation. That keeps runtime lookup simple at the cost of a very large generated function body.

## Dependencies

This header depends on declarations and macros defined elsewhere in libcpp. They are not declared locally in this file:

- `struct ucnrange`
- `cpp_reader`
- `cppchar_t`
- `cpp_error`
- `CPP_DL_ICE`
- Bitmask macros such as `C99`, `C11`, `CXX`, `CXX23`, `N11`, `NXX23`, `CID`, `NFC`, `NKC`, `CTX`
- The `bool`, `true`, and `false` definitions from the including compilation unit

It also depends conceptually on upstream Unicode data files, as indicated by the Unicode license block and the generated nature of both the range table and NFC exception logic.

## Integration Points

This file integrates into GCC's preprocessor Unicode identifier handling rather than standing on its own.

- `ucnranges[]` is consumed by libcpp code that validates universal character names and raw Unicode identifier code points against the active C/C++ standard mode.
- `check_nfc` is used when a candidate identifier contains characters whose validity depends on normalization context, especially combining marks and composition-sensitive sequences.
- Diagnostics flow outward through `cpp_error`, so failures are reported through libcpp's normal preprocessor diagnostic channel.

Because the file is included rather than compiled independently, its ABI surface is effectively the data layout and symbol names expected by the including translation unit.

## Risks

### Generated-data opacity

The file is difficult to audit manually. Most semantics are encoded indirectly in flag combinations and large switch tables, so accidental regeneration errors would be hard to spot by inspection.

### Tight coupling to external definitions

Because `struct ucnrange`, flag macros, and diagnostic types are all external, any layout or semantic drift in the including code can silently break interpretation of the table.

### Default diagnostic path

The `check_nfc` default branch raises `CPP_DL_ICE`, which indicates an internal consistency failure rather than a user-facing parse rejection. If callers can reach this path with legitimate Unicode input after a Unicode data update, GCC would surface an internal-error-style diagnostic instead of a normal validity error.

### Standard-version churn

Flags such as `CXX23` and `NXX23` show the table is version-sensitive. Updating language-standard support or Unicode annex rules requires coordinated regeneration; partial edits would be fragile.

### Performance and object size

The header is large (`5803` lines) and contains a massive static initializer plus a very large switch function. That increases parse/compile overhead for the including translation unit and makes diffs noisy.

## Test/Build Signals

- The file is clearly generated from Unicode source data rather than handwritten.
- Its successful use depends on the including libcpp translation unit compiling with the expected surrounding declarations and macros.
- No standalone tests or build rules are present in the file itself.
- The presence of `CPP_DL_ICE` in `check_nfc` implies there are expected invariants between the range table, caller dispatch logic, and the generated normalization exception set.
- Practical validation signals for this file would come from libcpp identifier parsing tests, Unicode UCN conformance tests, and regeneration diffs when Unicode or language-standard support changes.

