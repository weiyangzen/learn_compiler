# Research: sources/automake/t/pm/DisjConditions.pl

## Purpose
This Perl-side regression file probes Automake::Condition qw/TRUE FALSE/ through helper routines such as test_basics, build_set, test_invert. This Perl-side test validates Automake library behavior directly through helper subroutines, explicit expected-value tables, and a shared failure accumulator.

## Important APIs/Data Structures
Module imports such as `Automake::Condition qw/TRUE FALSE/`, `Automake::DisjConditions` are the primary API surface because they provide the Automake semantics being checked directly from Perl. The file structures its assertions through helper subroutines like `test_basics`, `build_set`, `test_invert`, `test_simplify`, `test_sub_conditions`, `test_ambig`, each covering one aspect of the imported module behavior. Direct library entry points exercised in the body include `Automake::Condition`, `Automake::DisjConditions`, so the effective data structures are Automake condition, disjunctive-condition, version, or wrapping objects plus table-driven expected results. Local data is mostly organized in lexical scalars and arrays such as `$true`, `$false`, `$cond`, `$other`, `$another`, `$set1`, `$set2`, `$set3`, `$one_cond_human`, `$merged1`, which hold expected inputs, intermediate objects, and the aggregate failure state.

## Control Flow
Execution starts with Perl module imports and initialization of a shared failure accumulator. The script then defines helper subroutines that build test vectors, call into the imported Automake modules, compare observed results to expected ones, and print mismatches when behavior diverges. The bottom of the file invokes those helpers or iterates explicit test tables and exits with the accumulated failure status so the outer harness can treat any mismatch as a failing test.

## Dependencies
The file depends on Perl and the specific `Automake::*` modules named in its `use` statements, with no broader project scanning or auxiliary source loading in the file body itself. Mismatch reporting is implemented with direct `print` calls, so stdout is diagnostic while process exit status remains the real contract with the surrounding test harness.

## Integration Points
These Perl tests integrate below the shell end-to-end layer by validating Automake library semantics directly, which narrows regressions down to parser, condition, version, or wrapping logic before full `automake` execution is involved. Because they manipulate condition objects explicitly, they backstop the same boolean simplification and implication rules later used when Automake expands conditionalized `Makefile.am` content.

## Risks
The expectations are heavily table-driven and often exact, so any deliberate semantic expansion or canonicalization change in the underlying modules can require synchronized test updates. Diagnostics are hand-built strings rather than structured assertion objects, which is simple but can make automated triage less precise when multiple cases fail.

## Test/Build Signals
The decisive signal is the script exit status: zero means every helper accepted the observed Automake module behavior, while non-zero means at least one semantic comparison failed. Printed mismatch lines identify the exact table entry or comparison that diverged, so stdout is part of the debugging signal even though it does not determine pass or fail on its own. Successful completion also confirms that the referenced Automake module APIs still exist and return data in the shapes expected by the fixture tables.
