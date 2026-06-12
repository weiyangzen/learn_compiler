# Research: sources/cmake/Source/cmCMakeString.cxx

## Purpose
Implements the behavior behind `cm::CMakeString`, the utility used by the `string()` command and `$<STRING:...>` generator expressions. The file turns a lightweight string wrapper into a mutating string toolbox for comparisons, substring extraction, regex and plain replacements, hashing, quoting, random generation, timestamps, UUID creation, and ASCII/hex conversions.

## Important APIs/Data Structures
- `cm::CMakeString::Compare`, `Find`, `Substring`, `Replace`, `Match`, `Strip`, `Quote`, `Repeat`, `Hash`, `FromASCII`, `ToHexadecimal`, `Random`, `Timestamp`, `UUID`.
- `cm::CMakeString::Regex`, `MatchItems`, `StripItems`, `QuoteItems`, `UUIDType`, `Case`, `UTC` control mode selection.
- `cm::String String_` stores either owned or borrowed data depending on construction.
- `cmStringReplaceHelper` encapsulates regex replacement validation and execution.
- `cmsys::RegularExpression` drives regex matching.
- `cmCryptoHash`, `cmTimestamp`, and `cmUuid` provide hashing, clock formatting, and namespace UUID generation.

## Control Flow
- `Compare` is a simple operator dispatch on the enum and returns a boolean relation result.
- `Replace` branches on regex mode. Regex mode clears stored regex matches in the optional `cmMakefile`, validates both the replacement expression and regex, then emits a new output string through `cmStringReplaceHelper`. Plain mode copies to `std::string` and uses `cmsys::SystemTools::ReplaceString`.
- `Match` always compiles the regex first and throws on invalid syntax. Single-match mode stores only the first match. All-match mode walks the input repeatedly, updates stored matches in the `cmMakefile`, handles zero-length matches with `NONEMPTY_AT_OFFSET`, and respects policy `CMP0186` for beginning-of-line anchoring semantics.
- `Substring` validates `begin` and `count` and throws `std::out_of_range` on invalid indices before slicing.
- `Strip` either trims whitespace or preprocesses away generator expressions.
- `Repeat` special-cases empty and one-character strings to avoid unnecessary allocation, otherwise reserves `size * count` and appends repeatedly.
- `Quote` escapes regex metacharacters through a hard-coded regex replacement helper.
- `Hash`, `FromASCII`, `Random`, `UUID` all validate inputs and throw for unsupported algorithms, malformed codes, empty alphabets or nonpositive lengths, malformed namespace UUIDs, or bootstrap-disabled features.

## Dependencies
- `cmMakefile` for regex match storage and policy lookup.
- `cmGeneratorExpression` for stripping generator expressions.
- `cmPolicies` for `CMP0186`.
- `cmSystemTools` for case conversion, random seeding, and identifier normalization.
- `cmCryptoHash`, `cmTimestamp`, `cmUuid`, `cmsys::RegularExpression`, `cmStringReplaceHelper`.

## Integration Points
- Called from higher-level command handlers implementing `string(...)`.
- Supplies behavior expected by generator-expression evaluation paths that need string transforms.
- Uses `cmMakefile` as the bridge back into CMake language state for regex match variables and policy-aware behavior.

## Risks
- `Random` seeds the C library RNG only once via static `Seeded`; behavior is process-global and not thread-isolated.
- Regex replacement and matching depend on external helper behavior and policy state, so subtle compatibility changes can come from policy upgrades.
- `Substring`, `Hash`, `UUID`, and ASCII conversion throw exceptions; callers must convert them into user-facing diagnostics correctly.
- `UUID` is unavailable during bootstrap and throws at runtime in that mode.

## Test/Build Signals
- Build dependencies include regex, hash, timestamp, and UUID support; bootstrap builds intentionally exclude UUID generation.
- Good regression targets are regex matching across `CMP0186`, zero-length regex matches, malformed replacement expressions, negative substring parameters, invalid hash names, and bootstrap behavior for `UUID`.
