# Chunk Research: chunk_31db3a873856_0010

Source path: `sources/gcc/Makefile.in`  
Line range: 67855-70192

## Scope

This chunk is the closing section of GCC's generated top-level `Makefile.in`. It begins in the tail of stage autoprofile teardown, defines the full stage autofeedback lifecycle and public autoprofiled bootstrap entry points, emits a large generated dependency graph between build/host/target modules, then ends with top-level configury regeneration rules and final GNU Make directives.

## APIs and Make Targets

- `stageautoprofile-end` tail, visible at lines 67855-67942, completes the previous chunk's stage cleanup by moving host module directories from active names back to `stageautoprofile-*` and restoring `prev-*` directories to `stage1-*`, then restoring the target subdir and removing `stage_current`.
- `stageautoprofile-bubble` at lines 67943-67955 bubbles rebuilds through stage autoprofile, depending on `stage1-bubble`; it skips when either `stageautoprofile-lean` or `stage1-lean` exists.
- `all-stageautoprofile` and `clean-stageautoprofile` are declared phony at lines 67957-67958, with `do-clean` depending on `clean-stageautoprofile`.
- `distclean-stageautoprofile` at lines 67967-67974 participates in cleanstrap-style cleanup by deleting `stageautoprofile-*` and removing `stage_last` if it names `stageautoprofile`.
- `stageautofeedback-start` at lines 67979-68140 creates/restores per-module stage directories for host modules and the target subdir. It writes `stage_current` and `stage_last` as `stageautofeedback`, creates `$(HOST_SUBDIR)`, moves `stageautofeedback-<module>` into active module names, and moves `stageautoprofile-<module>` into `prev-<module>` unless `stageautoprofile-lean` exists.
- `stageautofeedback-end` at lines 68141-68296 reverses `stageautofeedback-start`: active host modules become `stageautofeedback-<module>`, `prev-<module>` becomes `stageautoprofile-<module>`, the target subdir is similarly restored, and `stage_current` is removed.
- `stageautofeedback-bubble` at lines 68298-68310 depends on `stageautoprofile-bubble`, then conditionally runs `stageautofeedback-start` and `all-stageautofeedback` unless the current or previous stage is lean.
- `all-stageautofeedback`, `clean-stageautofeedback`, and `distclean-stageautofeedback` are declared at lines 68312-68351. `distclean-stageautofeedback` deletes `stageautofeedback-*` and clears `stage_last` if needed.
- Public bootstrap entry points `autoprofiledbootstrap` and `autoprofiledbootstrap-lean` at lines 68321-68342 set `stage_final` to `stageautofeedback`, run `stageautofeedback-bubble`, unstage, set `TFLAGS` from `STAGEautofeedback_TFLAGS`, and build `all-host all-target`. The lean variant passes `LEAN=:` into the bubble.
- `stageprofile-end` at lines 68358-68359 runs `distclean-stagefeedback`, connecting older profile stage cleanup to later feedback stages.
- `stagefeedback-start` at lines 68361-68369 links profile data files from every `prev-*` directory into the corresponding active stage directory, preserving directory structure with `mkinstalldirs` and linking files matching `*.*da`.
- `stage_last` and `stage_current` at lines 68374-68384 are non-phony bootstrap helper targets. `stage_last` ensures stage1 has been bubbled when target libraries need a compiler; `stage_current` either unstages an existing staged build or starts stage1.
- `restrap` at lines 68386-68390 removes stage directories for stage1 target and later stages, then depends on `all`.
- Lines 68393-70156 are mostly generated dependency APIs: `configure-*`, `all-*`, `info-*`, `dvi-*`, `pdf-*`, `html-*`, `install-*`, `install-strip-*`, `check-*`, `distclean-*`, and staged equivalents are given prerequisites across modules.
- GDB/Tk integration variables and targets appear at lines 70146-70151: `CONFIGURE_GDB_TK`, `GDB_TK`, and `INSTALL_GDB_TK` are substituted configure-time values used by `configure-gdb`, `all-gdb`, and `install-gdb`.
- Regeneration targets at lines 70162-70182 define `AUTOGEN`, rebuild `$(srcdir)/Makefile.in` from `Makefile.tpl` and `Makefile.def`, rebuild `Makefile` through `config.status`, recheck `config.status`, and rebuild `configure` with `AUTOCONF`.
- Final GNU Make directives at lines 70188-70190 use `.NOEXPORT:` and clear `MAKEOVERRIDES` so command-line variables are not propagated to submakes.

## Control Flow

The stage lifecycle follows a move-based state-machine pattern. A `*-start` target marks the active stage in `stage_current` and `stage_last`, creates missing stage-specific directories, then swaps saved stage directories into active module names. The matching `*-end` target moves active directories back into stage-specific names and restores the previous stage from `prev-*`. This chunk includes the end of the autoprofile stage and the full autofeedback stage.

Autoprofiled bootstrap control flow is:

1. `autoprofiledbootstrap` or `autoprofiledbootstrap-lean` writes `stageautofeedback` to `stage_final`.
2. It invokes `stageautofeedback-bubble`.
3. `stageautofeedback-bubble` first depends on `stageautoprofile-bubble`, which itself depends on `stage1-bubble`.
4. If no lean sentinel suppresses work, each bubble starts its stage and builds `all-stage<name>`.
5. The bootstrap target unstages and builds final `all-host all-target` with stage autofeedback flags.

Dependency control flow after line 68393 is declarative. The generated graph constrains configure/build/install/check order across modules and stages, with separate conditionals for `gcc-bootstrap`, `gcc-no-bootstrap`, `unless gcc-bootstrap`, and bootstrap-disabled target modules. Repeated staged rules ensure that the same prerequisite relationship exists for `stage1`, `stage2`, `stage3`, `stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, and `stageautofeedback`.

The final configury flow is also declarative: maintainers can regenerate `Makefile.in` from template definitions with `autogen`, regenerate `configure` with `autoconf`, and regenerate the local `Makefile` through `config.status`.

## State and Filesystem Effects

- Stage state files: `stage_current`, `stage_last`, and `stage_final` are written or removed by bootstrap targets. Their values select or record the active/final bootstrap stage.
- Stage directories: `stageautoprofile-*`, `stageautofeedback-*`, `stage1-*`, and `prev-*` are repeatedly moved with `mv`. These moves are the core state transition, not just cleanup.
- Host module directories under `$(HOST_SUBDIR)` are conditionally handled for modules such as `bfd`, `opcodes`, `binutils`, `fixincludes`, `gas`, `gcc`, `gmp`, `mpfr`, `mpc`, `isl`, `gold`, `gettext`, `ld`, `libbacktrace`, `libcpp`, `libcody`, `libdecnumber`, `libiberty`, `libiberty-linker-plugin`, `libiconv`, `zlib`, `lto-plugin`, `libctf`, `libsframe`, and `libgrust`.
- Target module state is handled through `$(TARGET_SUBDIR)` and stage-prefixed target subdir names.
- Lean sentinel files such as `stageautoprofile-lean`, `stage1-lean`, and `stageautofeedback-lean` alter control flow by allowing missing previous-stage directories or skipping rebuilds.
- `stagefeedback-start` creates directory trees and hard/symbolic links through `$(LN) -f` for profile data files matching `*.*da`, using `find`, `sort`, `sed`, and a subshell.
- Distclean/restrap rules remove whole families of stage directories with `rm -rf`, making stage name patterns part of the persistent build-state contract.

## Dependencies

The chunk depends on Make variables and macros defined elsewhere: `HOST_SUBDIR`, `TARGET_SUBDIR`, `srcdir`, `PWD_COMMAND`, `SHELL`, `MAKE`, `RECURSE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `STAGEautofeedback_TFLAGS`, `stage`, `unstage`, `LN`, `MAINT`, `gdbnlmrequirements`, and substituted placeholders such as `@CONFIGURE_GDB_TK@`, `@GDB_TK@`, `@INSTALL_GDB_TK@`, and `@serialization_dependencies@`.

External tools used directly include `mv`, `rm`, `cat`, `test`, `mkdir`, `find`, `sort`, `sed`, `autogen`, `autoconf`, and `config.status` via `$(SHELL)`.

Major generated dependency groups visible in this chunk include:

- Target libraries on staged or unstaged GCC/libgcc/libatomic/newlib/libgloss/libstdc++ prerequisites.
- GCC on GMP, MPFR, MPC, ISL, binutils, gas, ld, gold, gettext, libiconv, libiberty, libbacktrace, libcpp, libcody, libdecnumber, zlib, build texinfo/bison/flex/fixincludes/libcpp, and optional Rust support.
- Binutils, gas, ld, gold, bfd, opcodes, libctf, libsframe, and gprof/gprofng dependencies on each other and on libiberty/gettext/zlib/build tools.
- GDB-family dependencies among gdb, gdbserver, gdbsupport, gnulib, readline, sim, libtermcap, bfd, opcodes, libdecnumber, libctf, libbacktrace, GMP, MPFR, gettext, and libiconv.
- Tcl/Tk/Expect/Itcl/Sid dependency clusters.
- Language runtime dependencies for libgo, libgm2, libgrust, libga68, libgfortran, libphobos, libsanitizer, libvtv, libitm, libobjc, libgcobol, and libstdc++-v3.

The comments at lines 68529-68534 define the dependency policy: hard dependencies use direct prerequisites, while soft dependencies should use `maybe-*` targets so missing optional modules can be tolerated.

## Risks and Edge Cases

- The stage transitions are destructive directory renames. If interrupted between `mv` operations, the build tree can be left with mixed active, `prev-*`, and stage-prefixed directories.
- The `mv previous || test -f stageautoprofile-lean` pattern tolerates missing previous-stage directories only in lean mode. A misplaced or stale lean sentinel can mask missing build artifacts.
- Distclean and restrap rules use broad globs such as `stageautofeedback-*`, `stagefeedback-*`, and `stageautoprofile-*`; a nonstandard directory with a matching prefix in the build tree would be removed.
- `stagefeedback-start` assumes each `prev-*` entry is a directory suitable for `cd`; if the glob expands to a non-directory or remains literal in an unexpected shell mode, the loop can fail.
- The profile-data relinking pipeline uses generated shell commands from `find | sed | $(SHELL)`. File names with unusual characters, spaces, quotes, or newlines are risky because paths are embedded into shell text.
- Many dependency rules are generated and duplicated across all stages. A missing staged variant can produce stage-specific ordering bugs that are hard to see from one chunk.
- Optional dependency semantics depend on the correctness of `maybe-*` target definitions in earlier chunks. This chunk only consumes those targets.
- The final `.NOEXPORT` and `MAKEOVERRIDES=` change submake environment behavior globally; any target expecting command-line variable propagation would need explicit forwarding through the relevant `*_FLAGS_TO_PASS`.
- Configury regeneration targets are maintainer-oriented and depend on local versions of `autogen`, `autoconf`, and macro files. Regenerating with incompatible tool versions can produce large generated diffs.

## Unresolved Cross-Chunk References

- The beginning of `stageautoprofile-end` is outside this chunk; lines 67855-67942 only show its tail. The full start/end pairing and any earlier stageautoprofile setup must be read in the previous chunk.
- Definitions of `stage1-bubble`, `stageautoprofile-start`, `all-stageautoprofile`, `all-stageautofeedback`, `clean-stage*`, `distclean-stagefeedback`, `stage`, and `unstage` are outside this chunk.
- The conditional markers `@if gcc-bootstrap`, `@if gcc-no-bootstrap`, `@unless gcc-bootstrap`, and module-specific `@if <module>` are generated-template directives whose expansion rules are defined outside this generated section, likely in `Makefile.tpl`/`Makefile.def` and configure-time generation logic.
- `maybe-*` target behavior, including how absent modules become no-ops, is defined earlier in the Makefile. This chunk relies heavily on those targets but does not define them.
- The meaning and provenance of `lang_env_dependencies`, `target-*-bootstrap` conditions, and `@serialization_dependencies@` are not fully visible here.
- Variables substituted by configure, including GDB/Tk placeholders and `@MAINT@`, require configure context from `configure.ac`, generated `config.status`, and earlier Makefile definitions.
- The final file report should merge this chunk with earlier chunks covering module lists, recursive target definitions, bootstrap stage creation, and maybe-target generation to explain the complete top-level build graph.
