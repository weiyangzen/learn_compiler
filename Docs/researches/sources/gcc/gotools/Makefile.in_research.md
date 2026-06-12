# Research: sources/gcc/gotools/Makefile.in

## Purpose
`sources/gcc/gotools/Makefile.in` is the generated Automake template consumed by `configure` to produce the concrete `Makefile` for `gotools`. It combines Automake’s generic rule scaffolding with the project-specific build, install, and test logic derived from `Makefile.am`.

## Important APIs/data structures
- Automake-generated metadata drives regeneration and substitution: `am__aclocal_m4_deps`, `am__configure_deps`, `DIST_COMMON`, `CONFIG_CLEAN_FILES`, and `PROGRAMS`.
- Configure-substituted variables like `@NATIVE_TRUE@`, `@NATIVE_FALSE@`, `@CC@`, `@GOC@`, `@GOC_FOR_TARGET@`, `@host@`, and `@target@` encode the handshake between `configure` and make.
- Placeholder C source/object declarations such as `go_SOURCES = go.c` and `go_OBJECTS = go.$(OBJEXT)` come from Automake’s need to model programs structurally even though the real native build rules are later overridden by custom Go link recipes.
- Project-specific sections preserve the same key structures as `Makefile.am`: `libexecsubdir`, `GOCOMPILER`, `CHECK_ENV`, `ECHO_ENV`, `zdefaultcc.go`, the `check-*` targets, and `gotools.sum`/`gotools.log` assembly.

## Control flow
- The early part of the file is Automake boilerplate: make capability probing, install/uninstall helpers, dependency tracking setup, compiler command templates, and declaration of substituted variables.
- Regeneration dependencies are wired so `Makefile.in` can be rebuilt from `Makefile.am`, `configure.ac`, and the M4 includes when maintainer mode is active.
- Conditional substitutions split behavior on native versus non-native builds. Under `@NATIVE_TRUE@`, the file enables the real Go-tool source lists, environment setup, install hooks, and test targets. Under `@NATIVE_FALSE@`, Automake still retains default C-style link stubs and empty local install hooks.
- The generated rules then mirror `Makefile.am`: synthesize `zdefaultcc.go`, build/install tools, generate wrapper scripts, stage multiple temporary test directories, run targeted suites, and aggregate the results into GCC-style logs.
- Standard Automake phony targets such as `all-am`, `install-am`, `check-am`, `install-exec-am`, and `uninstall-am` wrap the local custom targets into the conventional recursive build lifecycle.

## Dependencies
- Generated from `Makefile.am` by Automake 1.15.1, as stated in the header.
- Depends on `configure` substitutions and M4 sources listed in `am__aclocal_m4_deps`, especially `../config/acx.m4`, `../config/depstand.m4`, `../config/lead-dot.m4`, `../config/override.m4`, and `configure.ac`.
- Uses standard Automake helper scripts and variables such as `depcomp`, `install-sh`, `missing`, and compiler/install substitutions resolved by `configure`.
- Like `Makefile.am`, it depends on the in-tree `libgo` sources, helper scripts, and Go toolchain variables supplied from the broader GCC build.

## Integration points
- This is the file `configure` reads to instantiate the final `Makefile`, so it is the immediate bridge between configuration and execution.
- The `@NATIVE_TRUE@`/`@NATIVE_FALSE@` markers show exactly where `configure`’s conditional results splice into build behavior.
- `install-exec-am` and `uninstall-am` incorporate the local hooks into Automake’s global installation framework, ensuring `gotools` artifacts participate in normal GCC package install flows.
- The explicit regeneration targets for `$(srcdir)/Makefile.in`, `$(top_srcdir)/configure`, and `$(ACLOCAL_M4)` connect this subdirectory back to Autotools maintenance workflows.

## Risks
- This file is generated; editing it directly is possible but non-durable, and changes will be overwritten the next time Automake regenerates it.
- The coexistence of generic Automake C-program placeholders and custom Go build rules can mislead readers into thinking the C stubs are authoritative. In practice, the `@NATIVE_TRUE@` custom rules are the meaningful execution path.
- Because many lines are guarded by substitution markers, debugging behavior from the static template alone can be error-prone unless you know which branches survive configuration.
- Tool-version drift matters: header provenance ties the file to Automake 1.15.1, so regeneration under a newer tool may introduce large mechanical diffs.

## Test/build signals
- The header identifies it as generated from `Makefile.am`, which is the first signal about edit durability and provenance.
- `am__configure_deps` and related regeneration rules show that maintainer builds expect `configure`, `aclocal.m4`, and `Makefile.in` to stay synchronized.
- `@NATIVE_TRUE@check: ...` plus the final failure gate in the generated rule confirm that tests are part of the supported native build lifecycle.
- `all-am: Makefile $(PROGRAMS) $(MANS)` and `install-man1` show that successful native builds are expected to emit both executables and manpages.
