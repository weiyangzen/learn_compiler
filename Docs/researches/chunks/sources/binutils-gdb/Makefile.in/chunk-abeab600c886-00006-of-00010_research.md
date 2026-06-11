## `sources/binutils-gdb/Makefile.in`

This chunk is the top-level recursive build orchestration for a large set of subprojects. It wires host-side modules (`c++tools`, `gnattools`, `lto-plugin`, `libcc1`, `gotools`, `libctf`, `libsframe`, `libgrust`) and one target-side module (`libstdc++-v3`) into the global `configure`/`all`/`check`/`install`/docs/clean lifecycle. The file is largely generated-pattern Make logic: each module gets `maybe-*` guards plus concrete targets that descend into `$(HOST_SUBDIR)/<module>` or `$(TARGET_SUBDIR)/libstdc++-v3` and re-run `$(MAKE)` with propagated toolchain and stage flags.

Important symbols and configuration visible here:
- Module enable guards: `@if <module>` and `@if <module>-bootstrap` decide whether targets exist at all.
- Directory roots: `$(HOST_SUBDIR)` for host tools/libraries, `$(TARGET_SUBDIR)` for target runtime/library pieces.
- Recursive build plumbing: `$(HOST_EXPORTS)`, `$(RAW_CXX_TARGET_EXPORTS)`, `$(BASE_FLAGS_TO_PASS)`, `$(FLAGS_TO_PASS)`, `$(TARGET_FLAGS_TO_PASS)`, `$(EXTRA_HOST_FLAGS)`, `$(EXTRA_TARGET_FLAGS)`.
- Triples/configure args: `$(HOST_CONFIGARGS)`, `$(TARGET_CONFIGARGS)`, `build_alias`, `host_alias`, `target_alias`.
- Stage/bootstrap controls: `stage_current`, `stage1-start` ... `stage4-start`, `stageprofile-start`, `stagetrain-start`, `stagefeedback-start`, `stageautoprofile-start`, `stageautofeedback-start`.
- Per-stage flags: `STAGE{1,2,3,4}_CFLAGS`, `CXXFLAGS`, `GENERATOR_CFLAGS`, `TFLAGS`, plus `POSTSTAGE1_HOST_EXPORTS` / `POSTSTAGE1_FLAGS_TO_PASS`.
- Special module flags:
  - `lto-plugin` adds `--enable-shared` and `@extra_linker_plugin_flags@ @extra_linker_plugin_configure_flags@`.
  - `libcc1` also configures with `--enable-shared`.
  - `stageautofeedback-*` builds pass `PERF_DATA=perf.data`.
  - `stageautoprofile-*` invokes `$$s/gcc/config/$(cpu_type)/$(AUTO_PROFILE)` before make.
- Shared clean/doc recipes export tool vars by iterating `for flag in ...; do eval ...; done`, then recurse with explicit `AR/AS/CC/CXX/LD/NM/RANLIB/DLLTOOL/WINDRES/WINDMC`.

Integration role:
- This is the coordinating layer between top-level GCC/binutils build stages and submodule-local `configure`/`Makefile`s.
- Host modules are built with host-oriented exports and sometimes bootstrap-stage variants; target `libstdc++-v3` is built with target exports and explicit `RAW_CXX_FOR_TARGET`.
- `configure-target-libstdc++-v3` includes multilib invalidation logic: it records `$(CC_FOR_TARGET) --print-multi-lib`, compares against `multilib.out`, and deletes the subdir `Makefile` if multilib layout changed, forcing reconfigure.
- `libstdc++-v3` configure also sets `CONFIG_SITE=no-such-file`, which intentionally blocks ambient site defaults from influencing target runtime configuration.

Dependencies visible in the chunk:
- Shell helpers/scripts: `$(SHELL)`, `$(srcdir)/mkinstalldirs`, `sed`, `cmp`, `mv`, `rm`.
- Submodule-local `configure` scripts under `$$s/$$module_srcdir/configure`.
- A valid cross/native toolchain in exported vars, especially `CC_FOR_TARGET`, `RAW_CXX_FOR_TARGET`, linker plugin flags, and multistage compiler flags.
- Existing stage machinery elsewhere in the top-level Makefile (`stage*-start`, `$(unstage)`, `stage_current`), referenced but not defined in this chunk.

Risks and edge cases:
- The file is highly repetitive; any generated-template drift can create subtle inconsistencies across modules or stages.
- The `eval`-based export loop for `$(EXTRA_HOST_FLAGS)` / `$(EXTRA_TARGET_FLAGS)` is shell-quoting sensitive; malformed values can break recursion or export wrong data.
- Reconfigure decisions depend on presence/absence of subdir `Makefile`; stale files can mask config changes except where explicit invalidation exists (`libstdc++-v3` multilib logic).
- Bootstrap-stage rules switch directories conditionally (`stageN-start`), so stage bookkeeping errors can send builds/cleans to the wrong tree.
- `lto-plugin`, `libctf`, `libsframe`, `libgrust`, and `libstdc++-v3` have many stage-specific entry points; failures are likely to be integration/configuration issues rather than local compilation logic.

Study notes:
- Read this as a macro-expanded dispatcher, not hand-written logic per module.
- The meaningful variations are: host vs target export set, shared-library configure flags, linker-plugin extras, and multistage bootstrap handling.
- `libstdc++-v3` is the most behaviorally distinct section in this chunk because of multilib cache invalidation and explicit target C++ compiler propagation.
- If debugging build behavior, start by tracing which `maybe-*` guard is active, then inspect the exact recursive `$(MAKE)` line and the exported stage/toolchain variables for that module.
