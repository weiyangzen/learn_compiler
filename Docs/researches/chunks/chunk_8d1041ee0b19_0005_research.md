# Chunk Research: chunk_8d1041ee0b19_0005

Source path: `sources/gcc/Makefile.in`

Line range: 30418-39054

## Scope and Boundary Notes

This chunk is a generated top-level GCC `Makefile.in` region for host-side subdirectories. It starts in the tail of a `libiconv` bootstrap configure recipe from the previous chunk, then covers the remainder of `libiconv`, a long sequence of ordinary host modules, the full `zlib` bootstrap block, and ends partway through the `c++tools` auxiliary target block. The visible modules are:

- `libiconv`
- `m4`
- `readline`
- `sid`
- `sim`
- `texinfo`
- `zlib`
- `gnulib`
- `gdbsupport`
- `gdbserver`
- `gdb`
- `expect`
- `guile`
- `tk`
- `libtermcap`
- `utils`
- `c++tools` partially, through the beginning of `install-info-c++tools`

All APIs in this chunk are make targets, phony aliases, and make variables generated behind autoconf-style conditionals such as `@if zlib`, `@if zlib-bootstrap`, and `@if gcc-bootstrap`.

## Exposed Make Targets and APIs

The primary API surface is a repeated target family for each host module:

- `maybe-configure-<module>` and `configure-<module>`
- `maybe-all-<module>` and `all-<module>`
- `maybe-check-<module>` and `check-<module>`
- `maybe-install-<module>` and `install-<module>`
- `maybe-install-strip-<module>` and `install-strip-<module>`
- documentation and metadata targets: `maybe-info-*`, `info-*`, `maybe-dvi-*`, `dvi-*`, `maybe-pdf-*`, `pdf-*`, `maybe-html-*`, `html-*`, `maybe-TAGS-*`, `TAGS-*`
- installation variants for generated docs: `maybe-install-info-*`, `install-info-*`, `maybe-install-dvi-*`, `install-dvi-*`, `maybe-install-pdf-*`, `install-pdf-*`, `maybe-install-html-*`, `install-html-*`
- validation and cleanup targets: `maybe-installcheck-*`, `installcheck-*`, `maybe-mostlyclean-*`, `mostlyclean-*`, `maybe-clean-*`, `clean-*`, `maybe-distclean-*`, `distclean-*`, `maybe-maintainer-clean-*`, `maintainer-clean-*`

For ordinary modules, `configure-<module>` creates `$(HOST_SUBDIR)/<module>`, computes the absolute or relative `topdir` for `$(srcdir)`, sets `module_srcdir=<module>`, and invokes `$$s/$$module_srcdir/configure` with `$(HOST_CONFIGARGS)`, `--build=${build_alias}`, `--host=${host_alias}`, and `--target=${target_alias}`. `all-<module>` depends on `configure-<module>`, enters `$(HOST_SUBDIR)/<module>`, and runs `$(MAKE)` with `$(BASE_FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, `$(STAGE1_FLAGS_TO_PASS)`, and `$(TARGET-<module>)`, where the visible default is usually `TARGET-<module>=all`.

`install-*` and `install-strip-*` are public install entry points. They depend on `installdirs`, run `$(unstage)`, export host variables, enter the module build directory, and invoke `$(MAKE) $(FLAGS_TO_PASS) install` or `install-strip`.

The documentation, tag, installcheck, and cleanup targets are make-level wrappers around matching subdirectory targets. They usually depend on `configure-<module>` and, for doc installation, on the relevant doc-producing target. Before entering the subdirectory they check for a generated Makefile such as `./m4/Makefile` or `./utils/Makefile`, export `$(HOST_EXPORTS)`, expand `$(EXTRA_HOST_FLAGS)` through a shell `eval`, and pass core tool variables (`AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, `WINDMC`) into the recursive make.

## Module-Specific Behavior

`libiconv` is already in progress at the chunk boundary. This chunk contains bootstrap configure targets for `stagefeedback`, `stageautoprofile`, and `stageautofeedback`, then `all-libiconv`, staged `all-*` and `clean-*` targets for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`, followed by normal check/install/doc/clean wrappers. `libiconv` has explicit no-op targets for unsupported `info`, `pdf`, `html`, `install-info`, `install-pdf`, and `install-html`. Its `dvi`, `TAGS`, `install-dvi`, `installcheck`, and cleanup targets still recurse into the subdirectory when supported by the subdirectory makefile.

`m4`, `readline`, `sid`, `sim`, `texinfo`, `gnulib`, `gdbsupport`, `gdbserver`, `gdb`, `expect`, `guile`, `tk`, and `utils` follow the ordinary host-module pattern. Their check, doc, installcheck, and cleanup targets mostly recurse into `$(HOST_SUBDIR)/<module>` with the corresponding submake target. `utils` has an explicit empty `check-utils`, so its check API exists but does not recurse.

`zlib` has a fuller bootstrap integration. The normal `configure-zlib` adds `@extra_host_zlib_configure_flags@` and `@host_libs_picflag@` to the configure command. Staged configure targets exist for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`. These set stage-specific `TFLAGS`, `CFLAGS`, `CXXFLAGS`, and `LIBCFLAGS`, use `$(POSTSTAGE1_HOST_EXPORTS)` after stage1, and add `--with-build-libsubdir=$(HOST_SUBDIR)` after stage1. Staged all targets join aggregate targets such as `all-stage1`, `all-stage2`, and so on, and staged clean targets join aggregate `clean-stage*` targets.

`libtermcap` follows the ordinary configure/all/install/doc wrapper pattern but marks `check`, `mostlyclean`, `clean`, `distclean`, and `maintainer-clean` as unsupported no-op targets.

`c++tools` starts at line 38830 and is incomplete in this chunk. Visible targets include configure, all, check, install, install-strip, info, dvi, pdf, html, TAGS, and the start of `install-info-c++tools`. `TAGS-c++tools` is explicitly unsupported and no-op. The rest of `install-info-c++tools` and later c++tools targets belong to the next chunk.

## Control Flow

Conditional inclusion is controlled by generated `@if`/`@endif` blocks. When a module conditional is false, the corresponding `maybe-*` target remains an empty phony placeholder; when true, `maybe-*` depends on the concrete target. Under `@if gcc-bootstrap`, normal configure/all targets also depend on `stage_current`, coupling host-library work to the active bootstrap stage.

The common configure flow is:

1. Optionally unstage with `@: $(MAKE); $(unstage)` for non-bootstrap modules.
2. Capture current build directory in `r` and source directory in `s` using `${PWD_COMMAND}`.
3. Skip if the target subdirectory already has a `Makefile`.
4. Create `$(HOST_SUBDIR)/<module>` with `$(SHELL) $(srcdir)/mkinstalldirs`.
5. Export host build variables through `$(HOST_EXPORTS)` and sometimes `$(POSTSTAGE1_HOST_EXPORTS)`.
6. Compute `topdir` from `$(srcdir)`, preserving absolute paths and creating a relative prefix for relative source trees.
7. Invoke the module's `configure` script with build/host/target aliases and module-specific flags.

The common all/check/install/doc/cleanup flow is recursive make delegation. Top-level targets act as orchestration shims; real work is performed in `$(HOST_SUBDIR)/<module>`. Most documentation and cleanup wrappers use `[ -f ./<module>/Makefile ] || exit 0` before recursion, making missing configured subdirectories a non-error.

Staged bootstrap flow for `libiconv` and `zlib` first ensures the requested stage is active by checking `$(current_stage)` and invoking `$(MAKE) <stage>-start` if needed. Stage-specific all targets then run recursive make in the module directory with stage variables. Stage clean targets select the correct build directory by checking whether `$(current_stage)` already matches; otherwise they test the staged directory marker such as `$(HOST_SUBDIR)/stage2-zlib/Makefile` and invoke the relevant `<stage>-start` target before cleaning the active module directory.

## State and Variables

Important state is primarily make and shell state:

- `$(HOST_SUBDIR)` is the root for host-module build directories.
- `$(srcdir)`, `${PWD_COMMAND}`, `r`, `s`, and computed `topdir` determine source/build path resolution.
- `build_alias`, `host_alias`, and `target_alias` are passed to every visible configure script.
- `$(HOST_CONFIGARGS)` carries top-level configure arguments to subconfigures.
- `$(HOST_EXPORTS)` exports host toolchain and environment values into subcommands.
- `$(POSTSTAGE1_HOST_EXPORTS)` is added for post-stage1 bootstrap builds.
- `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, `$(STAGE1_FLAGS_TO_PASS)`, and `$(POSTSTAGE1_FLAGS_TO_PASS)` control recursive make argument propagation.
- Stage variables such as `$(STAGE1_CFLAGS)`, `$(STAGE2_CFLAGS)`, `$(STAGEprofile_CFLAGS)`, `$(STAGEtrain_CFLAGS)`, `$(STAGEfeedback_CFLAGS)`, `$(STAGEautoprofile_CFLAGS)`, `$(STAGEautofeedback_CFLAGS)`, corresponding `CXXFLAGS`, `GENERATOR_CFLAGS`, `TFLAGS`, and `CONFIGURE_FLAGS` define bootstrap compilation and configure behavior.
- Per-module targets such as `TARGET-libiconv`, `TARGET-zlib`, and `TARGET-c++tools` default to `all` and are reused by staged variants.
- `$(current_stage)` governs whether a stage transition target such as `stage2-start` is invoked.
- Subdirectory `Makefile` existence is used as persistent state to skip configure or short-circuit ancillary targets.

## Dependencies

This chunk depends on top-level make definitions and targets outside the line range:

- definitions for `HOST_SUBDIR`, `HOST_EXPORTS`, `HOST_CONFIGARGS`, `BASE_FLAGS_TO_PASS`, `FLAGS_TO_PASS`, `EXTRA_HOST_FLAGS`, `STAGE*` variables, `POSTSTAGE1_*` variables, `PWD_COMMAND`, `SHELL`, `MAKE`, `unstage`, `installdirs`, and `current_stage`
- aggregate targets such as `all-stage1`, `clean-stage1`, `stage_current`, and all `<stage>-start` targets
- autoconf expansion of conditionals like `libiconv`, `libiconv-bootstrap`, `zlib`, `zlib-bootstrap`, `gcc-bootstrap`, `m4`, `readline`, `sid`, `sim`, `texinfo`, `gnulib`, `gdbsupport`, `gdbserver`, `gdb`, `expect`, `guile`, `tk`, `libtermcap`, `utils`, and `c++tools`
- external helper `$(srcdir)/mkinstalldirs`
- each module's own `configure` script and recursive makefile under the source tree
- configure substitutions such as `@host_libs_picflag@` and `@extra_host_zlib_configure_flags@`
- tool variables exported or passed to recursive make: `AR`, `AS`, `CC`, `CXX`, `LD`, `NM`, `RANLIB`, `DLLTOOL`, `WINDRES`, and `WINDMC`
- `$(cpu_type)` and `$(AUTO_PROFILE)` for `stageautoprofile-libiconv`, which runs `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before the recursive make

## Risks and Edge Cases

The recipes rely heavily on generated repetition. A wrong conditional or missing `@endif` can either erase an entire module API or expose targets for unavailable subdirectories. Because `maybe-*` targets are intentionally empty outside conditionals, missing dependencies can appear as successful no-ops.

Configure skipping is based only on `$(HOST_SUBDIR)/<module>/Makefile` existence. If configure inputs or flags change without removing that file, the top-level target will not reconfigure the module. This is especially relevant for stage-specific `libiconv` and `zlib` builds where flags differ per stage but the active directory path remains `$(HOST_SUBDIR)/<module>` after stage setup.

Path computation uses shell `case`, `sed`, and concatenation around `$(srcdir)` and `$(HOST_SUBDIR)`. The recipes handle absolute Unix paths and Windows drive prefixes, but unusual relative paths or spaces in directories may still be fragile because most subcommands are unquoted.

Documentation and cleanup recipes parse `$(EXTRA_HOST_FLAGS)` with shell `eval` after a `sed` rewrite. This preserves the generated Makefile's historical behavior but is sensitive to quoting and shell metacharacters inside flag values.

Staged clean targets depend on marker Makefiles under names such as `stage3-zlib` before invoking `<stage>-start`, then clean in the active module directory. If stage directory naming or stage-switch mechanics differ from these assumptions, a clean target may silently skip or clean the wrong active tree.

Unsupported targets are sometimes explicit no-ops (`libtermcap` clean family, `c++tools` TAGS, some `libiconv` docs), but other modules recurse and trust the subdirectory makefile. Callers cannot infer support only from the presence of a top-level phony target.

The chunk ends mid-recipe for `install-info-c++tools`, so any validation of dependency completion, command body, and final `@endif c++tools` requires the next chunk.

## Unresolved Cross-Chunk References

- The chunk begins with the final line of a `libiconv` configure recipe and `@endif libiconv-bootstrap`; the corresponding target start and earlier stage configure targets are in the previous chunk.
- Definitions for common variables, aggregate stage targets, and conditionals are outside this chunk.
- Earlier chunks likely define the normal `configure-libiconv`, `configure-stage1-libiconv`, `configure-stage2-libiconv`, `configure-stage3-libiconv`, `configure-stage4-libiconv`, `configure-stageprofile-libiconv`, and `configure-stagetrain-libiconv` targets that are prerequisites for visible `libiconv` all-stage targets.
- Later chunks must finish `install-info-c++tools` and the remaining `c++tools` target family after line 39054.
- The final per-file report should reconcile this chunk with neighboring chunks to ensure all generated module families are represented once and to avoid treating boundary fragments as standalone recipes.
