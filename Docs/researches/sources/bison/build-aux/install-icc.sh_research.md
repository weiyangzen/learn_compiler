# Research: sources/bison/build-aux/install-icc.sh

## Purpose
CI helper that downloads and silently installs Intel Parallel Studio/ICC into a Travis environment.

## Important APIs/Data Structures
Named shell/Perl/Python entry points visible in this file include `add_components()`.

## Control Flow
The file is largely declarative and is consumed directly by the surrounding build/test tooling rather than by a deep internal control flow.

## Dependencies
Needs `wget`, `realpath`, optional `sudo`, a writable temp area, and Intel’s online installer plus optional `INTEL_SERIAL_NUMBER`.

## Integration Points
Bison bootstrap/build infrastructure.

## Risks
Risks are mostly operational: stale generated files, broken release packaging, drift in external tool assumptions, or scripts that silently stop updating the intended artifacts. The script depends on obsolete Intel package names and download URLs, making bit-rot likely. It edits `~/.bashrc`, which is effective in CI but risky in broader environments because it persists across later shells.

## Test/Build Signals
The file contains little embedded self-check logic; validation mainly comes from the higher-level build or release path that consumes it.
