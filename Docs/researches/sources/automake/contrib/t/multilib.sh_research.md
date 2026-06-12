# Research: sources/automake/contrib/t/multilib.sh

## Purpose
This integration test exercises the contributed multilib support on both flat and recursive subpackages, including VPATH builds, installation, and `distcheck`.

## Important APIs/data structures
- Uses `required='gcc GNUmake'` plus `test-init.sh` to declare prerequisites.
- Synthesizes a fake compiler wrapper `mycc` that responds to `-print-multi-lib`.
- Builds a top-level project plus two subpackages, `libfoo` and `libbar`, each using `AM_ENABLE_MULTILIB` and `multilib.am`.

## Control flow
The script sets up local copies of `config-ml.in`, `symlink-tree`, and `multi.m4`, writes a top-level `configure.ac`/`Makefile.am`, creates `libfoo` and `libbar` subprojects with their own `configure.ac` and `Makefile.am` files, runs `aclocal`, `autoconf`, and `automake --add-missing` in each project, then validates two build modes. First it performs a VPATH build in `build/`, checking both normal and `debug/` multilib outputs plus `install` and `distcleancheck`. Then it runs an in-tree `./configure --enable-multilib --with-target-subdir=. CC=mycc`, `make check`, and `make distcheck`.

## Dependencies
- Requires GCC, GNU make, the Automake test harness, and the contributed multilib support files.
- Depends on recursive Autotools generation in synthetic subprojects.

## Integration points
This is the strongest validation of `contrib/multilib`: it exercises `multi.m4`, `config-ml.in`, `symlink-tree`, `multilib.am`, recursive subdirs, VPATH behavior, installation, and distribution checks together.

## Risks
- The test explicitly disables parallel make in generated makefiles because intermittent failures were observed and remained hard to reproduce.
- It relies on a custom fake compiler protocol; if Automake's multilib probing changes, the wrapper may stop matching expected flags.
- Recursive synthetic project generation means unrelated Autotools drift can break the test even if multilib logic itself is unchanged.

## Test/build signals
- Positive signals are the presence of both base and `debug/` `libfoo.a` and `libbar.a`, successful `install`, `distcleancheck`, and `distcheck`.
- The comments note historical parallel-make instability as a known negative signal.
