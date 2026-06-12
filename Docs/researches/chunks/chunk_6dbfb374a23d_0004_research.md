# Chunk Research: chunk_6dbfb374a23d_0004

Source path: `sources/gcc/Makefile.in`
Line range: 23390-30417

## Scope

This chunk is generated top-level make orchestration for host-side GCC support libraries. It begins in the middle of the `libbacktrace` bootstrap block and continues through complete blocks for `libcpp`, `libcody`, `libdecnumber`, `libgui`, `libiberty`, and `libiberty-linker-plugin`, then ends inside staged `libiconv` configure rules.

The visible Makefile "API" is a large set of public phony targets:

- Module configure targets: `configure-<module>`, `maybe-configure-<module>`, and staged variants such as `configure-stage1-libcpp`.
- Module build targets: `all-<module>`, `maybe-all-<module>`, and staged variants such as `all-stage3-libiberty`.
- Module clean targets: `clean-stageN-<module>`, `maybe-clean-stageN-<module>`, and normal `mostlyclean`, `clean`, `distclean`, `maintainer-clean`.
- Check and install targets: `check-<module>`, `install-<module>`, `install-strip-<module>`, `installcheck-<module>`.
- Documentation/tag targets: `info`, `dvi`, `pdf`, `html`, `TAGS`, and corresponding `install-*` variants, with module-specific no-op exceptions.

## Modules Covered

`libbacktrace` is already in progress at the chunk start. The visible part covers staged `all`/`clean` targets for stage 2 through stage autofeedback, then normal `check`, install, documentation, and clean-family targets.

`libcpp`, `libcody`, `libdecnumber`, `libiberty`, and `libiberty-linker-plugin` are bootstrap-capable modules in this range. Each follows the same generated pattern: configure once per stage, build for each stage, clean for each stage, then expose normal top-level module operations.

`libgui` is visible as a non-bootstrap host module in this chunk. It has configure, all, check, install, install-strip, documentation, install-documentation, installcheck, and clean-family targets, but no stage-specific bootstrap target family.

`libcody` has explicit no-op normal install and documentation targets for unsupported operations: `install-libcody`, `install-strip-libcody`, `info-libcody`, `dvi-libcody`, `pdf-libcody`, `html-libcody`, `TAGS-libcody`, and several `install-*` documentation targets. It still delegates `check`, `installcheck`, and clean-family operations to its subdirectory makefile.

`libiberty-linker-plugin` is special: it builds in `$(HOST_SUBDIR)/libiberty-linker-plugin`, but sets `module_srcdir=libiberty` and configures from the `libiberty` source tree. Its configure and make invocations add `@extra_host_libiberty_configure_flags@`, `--disable-install-libiberty`, `@extra_linker_plugin_flags@`, and `@extra_linker_plugin_configure_flags@`.

`libiconv` starts near the end. The visible portion covers normal `configure-libiconv` and staged configure targets through the beginning of `configure-stagetrain-libiconv`; the chunk cuts off before that rule completes.

## Control Flow

Most module blocks use Automake-style conditional markers such as `@if libcpp`, `@if libcpp-bootstrap`, and `@endif libcpp`. A `maybe-*` target is first declared empty, then conditionally given a dependency on the real target when the module is enabled. This lets aggregate top-level targets depend on `maybe-*` names without needing to know whether a module is configured in.

Bootstrap-aware modules additionally wire staged module targets into aggregate stage targets:

- `all-stageN: all-stageN-<module>`
- `clean-stageN: clean-stageN-<module>`
- `all-stageprofile`, `all-stagetrain`, `all-stagefeedback`, `all-stageautoprofile`, and `all-stageautofeedback` likewise receive module dependencies.

Each staged configure rule first ensures the active build tree is switched to the requested stage:

- `@[ $(current_stage) = stageN ] || $(MAKE) stageN-start`

Then it creates the host module build directory, exits early if a `Makefile` already exists, exports host and stage compiler flags, computes `topdir` from `$(srcdir)`, sets `module_srcdir`, and invokes the module `configure` script with build/host/target aliases and stage configure flags.

Each staged all rule depends on its matching staged configure rule, ensures the stage is current, exports root/source paths as `r` and `s`, sets `TFLAGS`, enters the module build directory, and runs sub-`make` with `$(BASE_FLAGS_TO_PASS)`, stage-specific `CFLAGS`, `GENERATOR_CFLAGS`, `CXXFLAGS`, `LIBCFLAGS`, target compiler flags, extra host flags, and the stage target variable.

Each staged clean rule checks whether the appropriate module Makefile exists in the current or staged build directory, starts the stage when needed, enters `$(HOST_SUBDIR)/<module>`, and runs sub-`make clean` with stage pass-through flags.

Normal check/install/doc/clean rules generally call `$(unstage)` first where needed, export `r` and `s`, apply `$(HOST_EXPORTS)` and sometimes `$(EXTRA_HOST_EXPORTS)`, then run a sub-`make` in the host module directory. Documentation and clean-family rules usually guard with `[ -f ./<module>/Makefile ] || exit 0`.

## State and Variables

Key state variables visible in this chunk:

- `current_stage` selects whether a stage start rule must run.
- `HOST_SUBDIR` names the active host build subdirectory. Clean rules also check stage-named sibling directories such as `stage2-libcpp`.
- `srcdir`, `PWD_COMMAND`, `r`, and `s` provide absolute or relative source/build roots to recursive make and configure.
- `TARGET-<module>` is normally `all`; `TARGET-stage...-<module>` aliases the module target for staged invocations.
- `STAGE1_*`, `STAGE2_*`, `STAGE3_*`, `STAGE4_*`, `STAGEprofile_*`, `STAGEtrain_*`, `STAGEfeedback_*`, `STAGEautoprofile_*`, and `STAGEautofeedback_*` drive compiler flags, generator flags, TFLAGS, and configure flags.
- `POSTSTAGE1_HOST_EXPORTS` and `POSTSTAGE1_FLAGS_TO_PASS` apply to stages after stage 1.
- `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, and `LIBCFLAGS_FOR_TARGET` are forwarded even though these are host-library rules.
- `AUTO_PROFILE`, `cpu_type`, and `PERF_DATA=perf.data` are used by autoprofile/autofeedback stages.
- Autoconf substitution tokens such as `@extra_host_libiberty_configure_flags@`, `@extra_linker_plugin_flags@`, `@extra_linker_plugin_configure_flags@`, and `@host_libs_picflag@` remain unresolved in the template.

## Dependencies

The chunk depends on top-level targets and variables defined outside the range: `stage_current`, all `stage*-start` targets, `installdirs`, `$(unstage)`, `$(HOST_EXPORTS)`, `$(EXTRA_HOST_EXPORTS)`, `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(EXTRA_BOOTSTRAP_FLAGS)`, `$(HOST_CONFIGARGS)`, aliases for build/host/target triplets, and module enablement conditionals.

Every module configure rule depends on the module source directory having a `configure` script under `$$s/<module_srcdir>/configure`. For `libiberty-linker-plugin`, the source directory is intentionally `libiberty`, not `libiberty-linker-plugin`.

Recursive make targets depend on generated subdirectory `Makefile`s and the standard make targets supported by each module. The chunk shows exceptions where unsupported targets are represented as explicit no-ops, especially for `libcody` and `TAGS-libdecnumber`.

## Risks and Edge Cases

The range is generated and highly repetitive. A small template change affects many targets, so inconsistencies can be subtle. Visible examples of intentional variation include `libcody` no-op targets, `libgui` using `$(unstage)` in more normal targets, `libiberty-linker-plugin` using a different source directory from its build directory, and `libiconv` adding `--disable-shared @host_libs_picflag@`.

Configure rules exit early when a module Makefile exists. This avoids repeated configuration but means changed configure flags may not take effect until the relevant subdirectory is cleaned.

The staged clean rules test for stage-specific Makefiles before calling `stage*-start`, but then clean `$(HOST_SUBDIR)/<module>` after the stage switch. Correctness depends on the broader stage-switch machinery mapping `$(HOST_SUBDIR)` consistently.

Documentation and clean-family rules parse `$(EXTRA_HOST_FLAGS)` with `eval` and `sed`. Values containing unusual shell quoting, embedded newlines, or unexpected `=` placement could be fragile.

Autoprofile stages execute `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before recursive make, while autofeedback stages pass `PERF_DATA=perf.data`. These depend on profile scripts/data outside this chunk and on the current working directory inside the module build tree.

## Unresolved Cross-Chunk References

The chunk begins mid-rule for `libbacktrace`; the start of the `all-stage1-libbacktrace` or neighboring bootstrap block is in the preceding chunk. That earlier context defines the target header and the initial recipe lines immediately before line 23390.

The chunk ends inside `configure-stagetrain-libiconv`. Later lines must complete that configure invocation and likely define the remaining `libiconv` staged configure, staged all/clean, check, install, documentation, and clean-family targets.

The conditional markers (`@if module`, `@endif module`) are generator/template syntax resolved by GCC's top-level configure machinery; the generating source and the complete module enablement list are outside this line range.
