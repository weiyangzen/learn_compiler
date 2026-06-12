# Research: sources/cmake/Source/cmStringReplaceHelper.cxx

## Purpose
`cmStringReplaceHelper.cxx` implements a regex-replacement helper that applies CMake-specific replacement semantics on top of `cmsys::RegularExpression`. It separates replacement-expression parsing from match iteration and optionally synchronizes regex match state back into a `cmMakefile`.

## Important APIs/Data Structures
- `cmStringReplaceHelper::cmStringReplaceHelper(...)`: stores the regex, compiles `cmsys::RegularExpression`, captures the replacement expression, and pre-parses replacements.
- `bool Replace(cm::string_view input, std::string& output)`: scans the input for regex matches and emits replaced output.
- `void ParseReplaceExpression()`: tokenizes the replacement expression into a vector of `RegexReplacement` items.
- `RegexReplacement`:
  - `Number < 0` represents literal text.
  - `Number >= 0` represents a capture-group backreference like `\0` through `\9`.
- State fields:
  - `RegularExpression`
  - `ReplaceExpression`
  - `Replacements`
  - `ErrorString`
  - `ValidReplaceExpression`
  - optional `cmMakefile* Makefile`

## Control Flow
- Construction compiles the regex and immediately parses the replacement expression.
- `ParseReplaceExpression` walks the raw replacement string left-to-right:
  - emits literal chunks between backslashes,
  - accepts `\0`-`\9` as capture references,
  - accepts `\n` and `\\`,
  - rejects unknown escapes or a trailing backslash and records an error.
- `Replace` clears the output and then loops over all regex matches:
  - selects anchor behavior based on policy `CMP0186`,
  - on each match optionally clears/stores match groups on the associated `cmMakefile`,
  - appends unmatched input preceding the match,
  - expands each parsed replacement token either as literal text or a capture group,
  - advances past the match and enables `NONEMPTY_AT_OFFSET` when the regex matched an empty span.
- After iteration, the function appends the remainder of the input.

## Dependencies
- `cmsys::RegularExpression` for regex compilation and matching.
- `cmMakefile` for policy lookup and persisted regex match captures.
- `cmPolicies` for `CMP0186`.
- Standard library `ostringstream` for detailed error construction.

## Integration Points
- The helper bridges low-level regex matching with CMake script semantics by updating makefile match variables after each successful match.
- Policy `CMP0186` changes how beginning-of-line anchoring behaves at non-zero offsets, so this helper is one of the places where policy state directly alters runtime regex behavior.
- Callers can validate both regex compilation and replacement-expression parsing separately using `IsRegularExpressionValid()` and `IsReplaceExpressionValid()`.

## Risks
- Replacement support is intentionally narrow: only single-digit backreferences, `\n`, and `\\` are recognized. Callers expecting richer syntax will fail.
- Empty-match handling is subtle. The `NONEMPTY_AT_OFFSET` toggle prevents infinite loops, so any change there risks non-termination or skipped replacements.
- Match-group references beyond `re.num_groups()` produce runtime failure during replacement rather than during parse time.
- Behavior depends on `cmMakefile` policy state when a makefile is attached, so standalone versus integrated use can differ.

## Test/Build Signals
- The implementation is compact but policy-sensitive, which makes it a likely target for focused unit or regression tests around empty matches, anchors, and invalid escapes.
- There are no platform guards here; behavior should be portable as long as `cmsys::RegularExpression` semantics remain stable.
- Error strings are explicit and deterministic, which is a signal that tests may compare exact messages.
