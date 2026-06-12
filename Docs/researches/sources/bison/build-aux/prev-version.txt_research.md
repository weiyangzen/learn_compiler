# Research: sources/bison/build-aux/prev-version.txt

## Purpose
Single-value data file recording the previous Bison release baseline used by release tooling.

## Important APIs/Data Structures
The only data payload is the previous-version scalar `2.0`, so consumers treat the file as a single-source version constant.

## Control Flow
The file is largely declarative and is consumed directly by the surrounding build/test tooling rather than by a deep internal control flow.

## Dependencies
The file has few explicit dependencies beyond the surrounding build/test harness that invokes it.

## Integration Points
Bison bootstrap/build infrastructure. Release helper scripts can consume the stored version number as a low-friction compatibility or changelog baseline.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts.

## Test/Build Signals
No executable self-test is embedded here; correctness is inferred from release tooling consuming the expected version string.
