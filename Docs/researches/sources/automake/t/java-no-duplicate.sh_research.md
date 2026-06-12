# Research: sources/automake/t/java-no-duplicate.sh

## Purpose
Test that some Java-related variables and rules are not repeatedly defined.

## Important APIs/Data Structures
- key `Makefile.am` assignments: `javadir = $(datadir)/java`, `java_JAVA = a.java`, `dist_java_JAVA = b.java`, `nodist_java_JAVA = c.java`, `nobase_java_JAVA = d.java`, `nobase_dist_java_JAVA = e.java`, `nobase_nodist_java_JAVA = f.java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `javadir`, `java_JAVA`, `dist_java_JAVA`, `nodist_java_JAVA`, `nobase_java_JAVA`, `nobase_dist_java_JAVA`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `$EGREP -i '\.stamp|\.class|java|classpath' Makefile.in # For debugging.`, `grep "^$var =" Makefile.in`, `test $(grep -c "^[$sp$tab]*$var[$sp$tab]*=" Makefile.in) -eq 1`, `grep '^classjava\.stamp:' Makefile.in`, `test $(grep -c "class.*java.*\.stamp.*:" Makefile.in) -eq 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `$EGREP -i '\.stamp|\.class|java|classpath' Makefile.in # For debugging.`, `grep "^$var =" Makefile.in`, `test $(grep -c "^[$sp$tab]*$var[$sp$tab]*=" Makefile.in) -eq 1`, `grep '^classjava\.stamp:' Makefile.in`, `test $(grep -c "class.*java.*\.stamp.*:" Makefile.in) -eq 1`.
