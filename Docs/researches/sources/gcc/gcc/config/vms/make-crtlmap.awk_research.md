# Research: sources/gcc/gcc/config/vms/make-crtlmap.awk

## Purpose
`make-crtlmap.awk` generates the initializer body for the VMS C runtime name translation table that `vms.cc` includes via `vms-crtlmap.h`. It converts a sorted textual map into C struct initializers and emits a `VMS_CRTL_MAXLEN` macro for buffer sizing.

## Important APIs/Data Structures
- AWK global state:
  - `is_first`: tracks comma placement between generated entries.
  - `maxlen` and `maxlen_name`: track the longest identifier for the emitted size macro.
  - `prev`: stores the previous input line to enforce sorted order.
  - `ORS=""`: suppresses AWK’s default record separator so the script can control formatting precisely.
- Generated record shape: `{ "<name>", <flag-expression> }`, where flags are emitted as `VMS_CRTL_*` bitmasks.
- Generated trailer macro: `#define VMS_CRTL_MAXLEN <n>`.

## Control Flow
- `BEGIN` initializes formatting and validation state.
- Comment or blank lines are skipped early.
- For each data line:
  - emits a separating comma after the first record,
  - verifies lexical sort order using the full original line,
  - updates maximum identifier length using `$1`,
  - prints a C initializer with either `0` or an ORed flag list.
- `END` emits the `VMS_CRTL_MAXLEN` macro after a blank line.

## Dependencies
- Depends on sorted, whitespace-separated input where the first field is the standard C name and remaining fields are flag suffixes matching `VMS_CRTL_*` constants.
- Its output is consumed by the C compiler as part of `vms-crtlmap.h`, which `vms.cc` includes into a static table initializer.

## Integration Points
- Directly feeds `sources/gcc/gcc/config/vms/vms.cc`, which expects entry records with `name` and `flags` fields plus the generated `VMS_CRTL_MAXLEN`.
- Build tooling must run this AWK script before compiling the VMS builtin-patching code when the map header is regenerated.

## Risks
- Sort validation is strict and compares full lines, so benign formatting changes can fail generation.
- The script assumes identifiers fit downstream fixed buffers sized from `VMS_CRTL_MAXLEN`; incorrect input can propagate into unsafe assumptions in generated C code.
- Because output formatting is hand-built with `ORS=""`, small edits can easily produce malformed C.

## Test/Build Signals
- Build signal: generation should fail fast with `Map not sorted!!` if the source map is unsorted.
- Integration signal: successful compilation of `vms.cc` against the generated header confirms the script emitted syntactically valid initializers and a size macro.
- Regression signal: changing a map entry’s flags should change the emitted `VMS_CRTL_*` expression exactly, which is easy to verify with diff-based tests.
