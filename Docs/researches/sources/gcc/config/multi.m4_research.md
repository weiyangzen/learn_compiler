# Research: sources/gcc/config/multi.m4

## Purpose
`multi.m4` enables GCC’s multilib configure plumbing, wiring top-level and subdirectory makefiles to rebuild per-multilib variants.

## Important APIs/Data Structures
The macro `AM_ENABLE_MULTILIB` parses `--enable-multilib`, computes `multi_basedir`, may relax `cross_compiling` to `maybe`, and installs `AC_OUTPUT_COMMANDS` that source `config-ml.in`.

## Control Flow
The macro first interprets the multilib option, defaulting to `yes`. It then computes the base source path differently for in-tree versus external `srcdir` cases, substitutes `multi_basedir`, and marks `cross_compiling=maybe` when extra multilib subdirs mean some variants may be cross even if the default build is not. During output generation it conditionally sources `config-ml.in` only when the rebuilt file set includes the targeted makefile.

## Dependencies
It depends on GCC’s multilib support file `config-ml.in` and on surrounding variables such as `with_target_subdir`, `with_multisrctop`, and `with_multisubdir`.

## Integration Points
This macro is the bridge between configure-time option parsing and make-time multilib recursion. The exported environment block in `AC_OUTPUT_COMMANDS` passes the necessary compilers and directory variables into `config-ml.in`.

## Risks
Because it mutates `cross_compiling` and shells out into generated output commands, its behavior is sensitive to ordering and to the exact set of configured files. Miscomputed `multi_basedir` breaks the whole multilib regeneration path.

## Test/Build Signals
Useful signals are the chosen `multilib` value, substituted `multi_basedir`, and whether generated makefiles contain the `config-ml.in` expansion. Multilib build failures often trace back here if directory recursion is wrong.
