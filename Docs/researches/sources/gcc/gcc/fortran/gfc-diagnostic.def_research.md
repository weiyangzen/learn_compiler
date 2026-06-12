# Research: sources/gcc/gcc/fortran/gfc-diagnostic.def

## Purpose

`gfc-diagnostic.def` is the Fortran front-end diagnostic-kind definition table. It lists the diagnostic categories consumed by macro expansion through `DEFINE_DIAGNOSTIC_KIND`, giving each kind an enum-like identifier, a human-readable prefix, and a classification string used by diagnostic machinery.

## Important APIs and Data Structures

- `DEFINE_DIAGNOSTIC_KIND(kind, prefix, classification)` is the only table hook used by this file.
- `DK_UNSPECIFIED` is first and has value zero when the including context expands this into an enum. It means no diagnostic kind has been specified or that an operation should not change the existing kind.
- `DK_IGNORED` represents diagnostics suppressed by diagnostic machinery without disabling the originating option.
- Real diagnostic kinds include `DK_FATAL`, `DK_ICE`, `DK_ERROR`, `DK_SORRY`, `DK_WARNING`, `DK_ANACHRONISM`, `DK_NOTE`, `DK_DEBUG`, `DK_PEDWARN`, `DK_PERMERROR`, `DK_WERROR`, and `DK_ICE_NOBT`.
- The second macro argument is the displayed prefix text, such as `"Fatal Error"`, `"internal compiler error"`, `"Error"`, `"Warning"`, or `"note"`.
- The third macro argument is a broader diagnostic class string such as `"error"`, `"warning"`, or `"note"`, with `NULL` for kinds that are internal, reclassified, or otherwise not directly mapped.

## Control Flow

There is no standalone runtime control flow. A consumer defines `DEFINE_DIAGNOSTIC_KIND` and includes this file to generate enum values, lookup tables, prefix arrays, or related diagnostic metadata.

The table order matters. `DK_UNSPECIFIED` must remain first so that it expands to zero in enum-style consumers. Subsequent entries define ignored, fatal/error, warning, note/debug, reclassified pedantic/permissive errors, warning-as-error accounting, and an internal-compiler-error kind that suppresses backtraces.

## Dependencies

The file depends on the including source to define `DEFINE_DIAGNOSTIC_KIND` with the desired expansion. It assumes GCC diagnostic infrastructure understands the `DK_*` identifiers and the class strings `"error"`, `"warning"`, and `"note"`.

The comments describe behavior that is implemented outside this file: ignored diagnostics, `-Werror` promotion counting, pedantic/permissive reclassification, and no-backtrace ICE handling.

## Integration Points

- Fortran diagnostic code includes this table to keep diagnostic kind identifiers and printable metadata synchronized.
- `DK_PEDWARN` and `DK_PERMERROR` integrate with code that later reclassifies diagnostics to warnings or errors depending on language mode/options.
- `DK_WERROR` integrates with warning-promotion accounting for `-Werror` and `-Werror=warning`.
- `DK_ICE_NOBT` integrates with driver or fatal-signal paths that need an ICE classification but must avoid printing a compiler backtrace.

## Risks

- Moving `DK_UNSPECIFIED` away from the first position would break the documented zero-value invariant.
- Changing prefixes or classification strings can affect user-visible diagnostic output, tests that match diagnostics, and tooling that consumes structured diagnostic categories.
- Giving a non-`NULL` class to reclassified kinds such as `DK_PEDWARN`, `DK_PERMERROR`, or `DK_WERROR` could conflict with later diagnostic policy logic.
- Adding new kinds requires updating every inclusion context that expands this table, not just this file.

## Test and Build Signals

Good signals are a successful Fortran front-end build, no enum/table size mismatches in diagnostic consumers, and passing diagnostics tests that check errors, warnings, notes, pedantic warnings, permissive errors, `-Werror` promotion, ignored diagnostics, and ICE formatting.

I did not run a local build or test suite for this research report.
