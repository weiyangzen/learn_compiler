# Research: sources/automake/t/pm/DisjCon3.pl

## Purpose
This Perl-side regression file exercises Automake::Condition qw/TRUE FALSE/ via direct calls such as Automake::Condition, Automake::DisjConditions. This Perl-side test validates Automake library behavior directly through helper subroutines, explicit expected-value tables, and a shared failure accumulator.

## Important APIs/Data Structures
Module imports such as `Automake::Condition qw/TRUE FALSE/`, `Automake::DisjConditions` are the primary API surface because they provide the Automake semantics being checked directly from Perl. Direct library entry points exercised in the body include `Automake::Condition`, `Automake::DisjConditions`, so the effective data structures are Automake condition, disjunctive-condition, version, or wrapping objects plus table-driven expected results. Local data is mostly organized in lexical scalars and arrays such as `$cond`, which hold expected inputs, intermediate objects, and the aggregate failure state.

## Control Flow
Execution starts with Perl module imports and initialization of a shared failure accumulator. The script then defines helper subroutines that build test vectors, call into the imported Automake modules, compare observed results to expected ones, and print mismatches when behavior diverges. The bottom of the file invokes those helpers or iterates explicit test tables and exits with the accumulated failure status so the outer harness can treat any mismatch as a failing test.

## Dependencies
The file depends on Perl and the specific `Automake::*` modules named in its `use` statements, with no broader project scanning or auxiliary source loading in the file body itself.

## Integration Points
These Perl tests integrate below the shell end-to-end layer by validating Automake library semantics directly, which narrows regressions down to parser, condition, version, or wrapping logic before full `automake` execution is involved. Because they manipulate condition objects explicitly, they backstop the same boolean simplification and implication rules later used when Automake expands conditionalized `Makefile.am` content.

## Risks
The expectations are heavily table-driven and often exact, so any deliberate semantic expansion or canonicalization change in the underlying modules can require synchronized test updates.

## Test/Build Signals
The decisive signal is the script exit status: zero means every helper accepted the observed Automake module behavior, while non-zero means at least one semantic comparison failed. Successful completion also confirms that the referenced Automake module APIs still exist and return data in the shapes expected by the fixture tables.
