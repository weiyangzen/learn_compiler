# Research: sources/automake/t/doc-parsing-buglets-colneq-subst.sh

## Purpose
Check a documented limitation of the Automake's Makefile parser w.r.t. POSIX variable substitutions used in the name of targets. See Section "General Operation" in the Automake manual. If you cause some parts of this test to fail, chances are that you've improved the Automake parser ;-) See: <https://lists.gnu.org/archive/html/automake/2010-08/msg00074.html> or: <http://thread.gmane.org/gmane.comp.sysutils.automake.general/11943/focus=11962>

## Important APIs/Data Structures
- Temporary fixtures and outputs include `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL` in the sequence required by the scenario.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`.
- Supporting shell utilities include `grep`.

## Integration Points
- The main integration point is the generated `Makefile.in`/`configure` pair and the observable build-system behavior derived from them.

## Risks
- The scenario is guarding against cases where generated build files look plausible but encode the wrong dependency edges or target behavior once executed.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep 'bad characters.*variable name.*\$(FOO' stderr`; `grep ':=.*assignments.*not portable' stderr`.
- Validation is primarily static here: the script inspects generated `Makefile.in` or `configure` text to confirm the expected rule emission.
