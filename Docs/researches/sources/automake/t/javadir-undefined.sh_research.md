# Research: sources/automake/t/javadir-undefined.sh

## Purpose
Use of JAVA primary should not allow the use of the 'java_' prefix when $(javadir) is undefined.  Otherwise, we could silently end up with a broken Makefile.in (where "make install" doesn't install the *.class files). See automake bug#8461.

## Important APIs/Data Structures
- the script mostly interacts through shell commands and the shared `test-init.sh` helpers rather than custom functions

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `AUTOMAKE_fails`, `grep '^Makefile\.am:1:.*java_JAVA.*javadir.* undefined' stderr`, `$EGREP '(uninitialized|line) ' stderr && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `AUTOMAKE_fails`, `grep '^Makefile\.am:1:.*java_JAVA.*javadir.* undefined' stderr`, `$EGREP '(uninitialized|line) ' stderr && exit 1`.
