# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/test_all_switches.sh

## Purpose
This shell script is a brute-force compatibility test driver for `stdcompat` across every installed OPAM switch. It rebuilds and tests the project twice per switch: once with default configuration and once with `--disable-magic`.

## Important APIs/Data Structures
- `opam switch -i -s`: enumerates installed switches.
- `opam switch <version>` and `eval \`opam config env\``: select and activate each compiler environment.
- Build/test commands:
  - `./configure`
  - `make clean`
  - `make`
  - `make tests`
  - `./configure --disable-magic`

## Control Flow
1. `set -e` makes the script fail fast on the first command error.
2. The `for` loop iterates over each installed OPAM switch name.
3. For each switch, it activates the switch and refreshes shell environment variables.
4. It performs a clean configure/build/test cycle.
5. It repeats the cycle with `--disable-magic` to validate the alternate configuration mode.

## Dependencies
- Requires `bash`, `opam`, and a populated set of installed switches.
- Assumes the current directory is the `stdcompat` project root with `configure`, `Makefile`, and `tests` targets.

## Integration Points
- Integrates directly with OPAM-managed compiler matrices.
- Exercises the same configure/build/test interface that CI or release validation would use, but across the local developer’s installed switch set.

## Risks
- Backtick command substitution and sequential `opam switch` mutations make the script shell- and environment-sensitive.
- The script can be slow on systems with many switches because it performs full rebuilds for each one.
- It assumes every switch has compatible dependencies already available.
- `make clean` between modes prevents contamination, but failures can still leave the workspace configured for the last attempted switch.

## Test/Build Signals
- This file is itself a strong build signal: compatibility is expected to be demonstrated over a broad compiler matrix.
- A successful run proves both default and `--disable-magic` configurations compile and pass tests on every installed switch.
