# Research: sources/gcc/depcomp

## Purpose
`depcomp` is Automake's dependency-tracking wrapper script, vendored into GCC to compile sources while generating dependency files as a side effect across many compiler families and platforms.

## Important APIs/data structures
Its external API is environment-driven: `depmode`, `source`, `object`, `DEPDIR`, `depfile`, `tmpdepfile`, and `libtool` must be set before invocation. Internal helper functions are `set_dir_from`, `set_base_from`, `make_dummy_depfile`, and `aix_post_process_depfile`. The large `case "$depmode"` dispatch is the core control structure, with modes such as `gcc3`, `gcc`, `aix`, `tcc`, `pgcc`, `hp2`, `tru64`, `msvc7`, `dashmstdout`, `makedepend`, `cpp`, `msvisualcpp`, and `none`.

## Control flow
After help/version handling, the script derives dependency-file paths, normalizes some mode aliases, and dispatches to the selected dependency mode. Each mode runs the compiler in its compiler-specific way, rewrites or post-processes emitted dependency output into Automake-compatible `.Po` files, and often adds dummy header targets to avoid the deleted-header problem. Failure paths remove temporary dependency files before exiting.

## Dependencies
It depends on POSIX shell utilities plus mode-specific tools and compiler behaviors, including `sed`, `tr`, `grep`, `sort`, `sleep`, `mkdir`, `makedepend`, `cygpath`, and whichever compiler is being wrapped. It is tightly coupled to Automake/depend.m4 conventions and comments; some dead-looking branches exist purely so configure-time probes can grep this script.

## Integration points
This script sits directly in the generated build pipeline for make-based dependency tracking. `configure` and Automake-generated makefiles select a `depmode`, then invoke `depcomp` around compile commands so included `.Po` files stay current.

## Risks
The file is portability glue, so complexity is concentrated in platform-specific corner cases and text rewrites. Small changes can break obscure toolchains because the script's comments and branch names are also part of Automake's detection protocol. Several modes rely on fragile compiler output parsing, lock directories, or stdout preprocessing conventions that are easy to regress.

## Test/build signals
The main signal is whether a compile both succeeds and leaves a valid dependency file in the expected `.deps` location. Missing `depfile`s, dummy-only depfiles, or make failures after header deletion are concrete signs that a selected `depmode` is not behaving correctly on the host toolchain.
