# Research: sources/gcc/contrib/config-list.mk

## Purpose
`config-list.mk` is a makefile for mass-configuring and mass-building GCC across a large predefined target matrix covering `config.gcc` cases. It is a maintainer-oriented orchestration file for stress-testing configuration coverage rather than part of the normal build.

## Important APIs/Data Structures
The main data structure is `LIST`, a long whitespace-separated target/configuration inventory whose items may include embedded `OPT...` fragments that are translated into configure flags. Derived variables include `LOGFILES`, `GCC_SRC_DIR`, `TEST`, `host_options`, and `OPT_IN_LANGUAGES`. Pattern rules map each target name to a build directory and a `log/%-make.out` file.

## Control Flow
Running `make all` expands `LOGFILES`, ensuring `make-log-dir` first verifies `$(GCC_SRC_DIR)/MAINTAINERS` exists. For each target in `LIST`, the rule creates a build directory, normalizes the target triplet with `config.sub`, chooses extra languages based on target family, and runs GCC `configure` with translated `OPT` fragments and `--enable-werror-always`. The second-stage pattern rule runs `$(MAKE) -C $< $(TEST)`, captures output to `log/...-make.out`, and removes the build directory on success.

## Dependencies
It depends on GNU Make features, a GCC source tree with `configure`, `config.sub`, and `MAINTAINERS`, plus standard shell utilities such as `awk`, `mkdir`, and `pwd`. Actual builds also require host toolchains capable of supporting the enabled language set, notably Ada and optionally Modula-2.

## Integration Points
This file integrates with maintainer build farms or large scratch build directories. Consumers typically invoke it from a separate build tree and use the generated `log/*-config.out` and `log/*-make.out` files as coverage evidence for configure/build health across targets.

## Risks
The matrix is extremely resource-intensive; the file comments warn of hundreds of gigabytes of disk usage. Hard-coded host options (such as `--with-mpc=/opt/cfarm/mpc`) and broad language enablement mean portability is environment-sensitive. The `OPT` encoding inside target names is clever but brittle if target strings contain similar substrings unexpectedly.

## Test/Build Signals
This file is itself a build signal generator: successful `log/%-make.out` creation represents a passed build target, while configuration output lands in `log/%-config.out`. `show` prints the active target matrix, and the existence check on `MAINTAINERS` prevents accidental execution from the wrong source location.
