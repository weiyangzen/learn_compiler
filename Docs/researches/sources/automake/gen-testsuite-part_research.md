# Research: sources/automake/gen-testsuite-part

## Purpose
This Perl generator produces a makefile fragment for the Automake testsuite, deriving extra test dependencies and auto-generated wrapper tests from the hand-written test corpus.

## Important APIs/data structures
- Helper subs: `unindent`, `atomic_write`, `line_match`, `write_wrapper_script`, `get_list_of_tests`, and `parse_options`.
- Two configuration hashes drive the generator: `%deps_extractor` maps source-pattern detectors to extra dist/nodist prerequisites, and `%test_generators` maps pattern detectors to wrapper-test creation rules.
- Runtime collections include `@all_tests`, `@generated_tests`, and `%wrapper_setups`.

## Control flow
The script parses `--srcdir`, obtains the authoritative test list by invoking `make -f t/list-of-tests.mk print-list-of-tests`, prints a generated fragment header, scans each test for wrapper-generation patterns, writes wrapper shell scripts atomically, prints make dependencies from wrapped tests to their originals, synthesizes many `depcomp` TAP tests across dependency modes and libtool/non-libtool variants, appends the generated tests to the master test list, then scans all tests again through `%deps_extractor` rules to emit `EXTRA_DIST` additions and `.log` prerequisites.

## Dependencies
- Requires Perl and `Getopt::Long`.
- Calls `make` on `t/list-of-tests.mk`.
- Reads test scripts from the build tree or `srcdir`, and emits shell wrapper tests plus a generated makefile fragment consumed during bootstrap.

## Integration points
`bootstrap` runs this script to regenerate `t/testsuite-part.am`. The generated fragment becomes part of the testsuite build graph, ensuring helper prerequisites and synthesized sibling tests stay in sync with the hand-written tests.

## Risks
- The generator infers behavior from regex searches over test scripts, so comment text or accidental string matches can create spurious wrappers or dependencies.
- It shells out to `make` to discover tests, making it sensitive to list-of-tests target drift.
- Generated tests are written read-only, which is correct for build hygiene but can surprise ad hoc local editing.

## Test/build signals
- The expected output is a complete `t/testsuite-part.am` containing generated `generated_TESTS` entries and dependency stanzas.
- Bootstrap success depends on this script finishing without missing listed tests or write failures.
