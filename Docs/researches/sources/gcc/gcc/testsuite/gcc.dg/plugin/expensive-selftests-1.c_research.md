# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/expensive-selftests-1.c

## Purpose
- Minimal translation unit used only to load the expensive selftests plugin and capture its summary line.
- All interesting work happens in the plugin's `PLUGIN_FINISH` callback rather than in user code.

## Important APIs/Data Structures
- The source-side surface is just `int not_empty;` plus one `dg-regexp` that matches either a selftest summary or a disabled-build note.
- The regexp intentionally supports both checking and non-checking compiler builds.

## Control Flow
- Compilation of the trivial file loads the plugin; at finish time the plugin either runs its expensive selftests or reports that self-tests are unavailable.
- The harness succeeds if the final emitted line matches one of the two allowed forms.

## Dependencies
- Depends on `expensive_selftests_plugin.cc` and on the build configuration deciding whether `CHECKING_P` is enabled.
- No runtime execution is needed beyond compilation.

## Integration Points
- Direct consumer of `expensive_selftests_plugin.cc`.
- Its permissive regexp is designed to keep the test portable across GCC build flavors.

## Risks
- The file proves that the plugin reported an overall outcome, but not which subtests ran.
- Summary-line wording changes in the selftest runner can break the regexp.

## Test/Build Signals
- Acceptance is a single `dg-regexp` line.
- A checking build should report pass counts and timing; a non-checking build should report that self-tests are not enabled.
