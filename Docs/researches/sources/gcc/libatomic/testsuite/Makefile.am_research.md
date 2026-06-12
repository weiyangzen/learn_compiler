# Research: sources/gcc/libatomic/testsuite/Makefile.am
## Purpose
- Defines the libatomic testsuite's Automake metadata and how DejaGnu/Expect are located and invoked.

## Important APIs/Data Structures
- Sets `AUTOMAKE_OPTIONS = foreign dejagnu`.
- Computes `gcc_version`, `EXPECT`, `_RUNTEST`, `RUNTEST`, and `EXTRA_DEJAGNU_SITE_CONFIG`.

## Control Flow
- Uses shell substitutions to prefer in-tree `expect` and `runtest` binaries when they exist, otherwise falling back to PATH lookups.
- Exposes the extra site config file so DejaGnu gets libatomic-specific target settings.

## Dependencies
- Depends on Automake with DejaGnu support, GCC's `BASE-VER`, and neighboring `expect` and `dejagnu` trees in a full GCC build.

## Integration Points
- Connects the libatomic tests in `testsuite/libatomic.c` to the shared GCC/DejaGnu harness.
- Feeds generated values into the derived `Makefile.in`.

## Risks
- The harness is sensitive to source-tree layout; moving the testsuite outside the expected GCC super-tree can break `EXPECT` or `RUNTEST` discovery.
- If `libatomic-site-extra.exp` is wrong or missing, target-specific effective-target logic can misbehave.

## Test/Build Signals
- A correct build produces a runnable `RUNTEST` command and the extra site config.
- The presence of `dejagnu` in `AUTOMAKE_OPTIONS` is the key signal that this directory is test-harness focused rather than ordinary program build logic.
