# Research: sources/gcc/libatomic/Makefile.in

## Purpose
`sources/gcc/libatomic/Makefile.in` is the generated Automake output consumed by `config.status` to produce the configured libatomic makefile. It expands the declarative logic from `Makefile.am` into concrete make rules, substituted variables, conditionally prefixed lines, and standard Automake maintenance targets.

## Important APIs/Data Structures
- Configure-substituted variables near the top include canonical target metadata, install directories, `tmake_file`, `toolexecdir`, `toolexeclibdir`, `config_path`, and `SIZES`.
- Core library outputs remain `toolexeclib_LTLIBRARIES = libatomic.la` and `noinst_LTLIBRARIES = libatomic_convenience.la`.
- Conditionalized fragments are represented through Automake markers such as `@PARTIAL_VXWORKS_FALSE@`, `@HAVE_IFUNC_TRUE@`, `@ARCH_X86_64_TRUE@`, and `@LIBAT_BUILD_VERSIONED_SHLIB_GNU_TRUE@`.
- The generated object-construction machinery preserves the important variables from the `.am` source: `PAT_SPLIT`, `PAT_BASE`, `PAT_N`, `PAT_S`, `M_DEPS`, `M_SIZE`, `M_IFUNC`, `M_FILE`, `all_c_files`, `M_SRC`, and `libatomic_la_LIBADD`.
- Standard Automake regeneration state includes `$(srcdir)/Makefile.in`, `$(top_builddir)/config.status`, `$(top_srcdir)/configure`, `$(ACLOCAL_M4)`, `auto-config.h`, and `stamp-h1`.

## Control Flow
- The file begins with variable substitution blocks emitted by configure, which bind build-time paths and feature decisions into the make environment.
- It then instantiates the main libatomic library definitions, conditionally selecting version scripts, Darwin rpath flags, source lists, synthetic-object variables, and IFUNC compiler options through `@...@` prefixes.
- In the normal non-`PARTIAL_VXWORKS` path, the generated object machinery constructs the size- and alternative-specific `.lo` files that back `libatomic_la_LIBADD`.
- Standard Automake targets handle regeneration: `$(srcdir)/Makefile.in` can rerun `automake`, `Makefile` can rerun `config.status`, `$(top_srcdir)/configure` can rerun `autoconf`, and `$(ACLOCAL_M4)` can rerun `aclocal`.
- Header generation is explicit: `auto-config.h` depends on `stamp-h1`, which calls `config.status auto-config.h`, while `auto-config.h.in` is regenerated with `autoheader` in maintainer mode.
- Library build and install behavior include the special `all-multi`, `all-local`, and `stmp-libatomic` targets, which ensure generated objects exist, copy the built library into the GCC object directory, optionally create `as-needed` aliases, and remove the copied `.la`.
- Standard Automake cleaning logic covers libtool outputs, dependency fragments, and recursive subdirectories.

## Dependencies
- Depends on the corresponding `configure` and `config.status` outputs to replace `@...@` placeholders and select active conditional branches.
- Requires GNU make-compatible features used by Automake-generated rules and the libatomic custom pattern logic.
- Inherits runtime dependencies on libtool, automake helper scripts, `auto-config.h.in`, `../multilib.am`, and any target-specific `tmake_file`.
- The generated file expects the same source-tree contents as `Makefile.am`, including source files, mapping scripts, and multilib support files.

## Integration Points
- Acts as the bridge between Autotools generation and the final configured `Makefile` used by the GCC build.
- Integrates with maintainer workflows by embedding the commands to regenerate itself, `configure`, `aclocal.m4`, and `auto-config.h.in`.
- Pulls in `$(tmake_file)` and `../multilib.am`, so target-specific and GCC-wide multilib logic can alter the default libatomic build.
- Preserves the special copy-to-`gcc_objdir` behavior used by other GCC stages to locate libatomic during the compiler build.

## Risks
- Because this file is generated, manual edits are non-durable and may desynchronize from `Makefile.am`.
- The dense `@COND_TRUE@...` encoding makes active behavior harder to inspect, which increases the chance of missing target-specific branches during review.
- Regeneration targets depend on specific tool versions and maintainer-mode gating; environment drift can create noisy diffs or regeneration failures.
- The configured `SIZES` and IFUNC conditionals mean that one static read of `Makefile.in` does not reveal a single concrete build graph; behavior varies materially by configure result.

## Test/Build Signals
- The presence of `SUBDIRS = testsuite` and recursive `all-recursive` machinery signals that libatomic validation is part of the normal build tree.
- `auto-config.h` generation is an explicit signal that configure-time feature tests feed a generated header consumed by compilation.
- `all-multi`, `all-local`, and `stmp-libatomic` are important build milestones beyond the default Automake library rules.
- Embedded regeneration rules for `Makefile.in`, `configure`, and `aclocal.m4` show that maintainers expect this file to be reproducible from its Autotools sources.
