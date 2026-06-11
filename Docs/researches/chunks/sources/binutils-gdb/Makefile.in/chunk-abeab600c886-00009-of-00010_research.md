## `sources/binutils-gdb/Makefile.in`

This chunk is the top-level recursive-make glue for GCC target runtime libraries and bootstrap stage management. It configures, builds, checks, installs, documents, cleans, and stage-switches target-side runtimes such as `libgomp`, `libitm`, `libatomic`, `libgrust`, and `libgcobol`, then defines the multi-stage bootstrap pipeline (`stage1`..`stage4`, `stageprofile`, `stagetrain`, `stagefeedback`, `stageautoprofile`, `stageautofeedback`) used to rebuild GCC and compare stage outputs.

Important symbols and configuration visible here:
- Directory/stage routing: `TARGET_SUBDIR`, `HOST_SUBDIR`, `stage_current`, `stage_last`, `prev-*`, `stage*-*`.
- Recursive export/flags: `NORMAL_TARGET_EXPORTS`, `HOST_EXPORTS`, `BASE_FLAGS_TO_PASS`, `TARGET_FLAGS_TO_PASS`, `EXTRA_TARGET_FLAGS`, `GCC_FLAGS_TO_PASS`, `RECURSE_FLAGS_TO_PASS`.
- Target configure inputs: `TARGET_CONFIGARGS`, `build_alias`, `host_alias`, `target_alias`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, `LIBCFLAGS_FOR_TARGET`.
- Stage-specific tuning: `STAGE1_TFLAGS`..`STAGE4_TFLAGS`, `STAGEprofile_*`, `STAGEtrain_*`, `STAGEfeedback_*`, `STAGEautoprofile_*`, `STAGEautofeedback_*`.
- Multilib invalidation: `$(CC_FOR_TARGET) --print-multi-lib` writes `multilib.tmp/out`; if changed, the subtree `Makefile` is removed to force reconfigure.
- Profile/bootstrap extras: `AUTO_PROFILE`, `cpu_type`, `PERF_DATA=perf.data`, `LEAN`, `STAMP`, `objext`, `compare`, `compare3`, `do-compare`, `do-compare3`.

Dependencies and integration role:
- Each target runtime subtree is configured by invoking its own `configure` script under `$(TARGET_SUBDIR)/<lib>`, passing top-level aliases and target config args.
- `libgomp` and `libatomic` have explicit stage-aware bootstrap rules; `libitm`, `libgrust`, and `libgcobol` in this chunk show only the non-staged top-level pattern.
- Language test aliases wire runtime checks into compiler testing: `check-c++` depends on `check-target-libstdc++-v3`, `check-target-libitm-c++`, and `check-target-libgomp-c++`; `check-fortran` pulls in `libgomp` Fortran checks; `check-cobol` pulls in `libgcobol`.
- Bootstrap targets (`bootstrap`, `bootstrap4`, `profiledbootstrap`, `autoprofiledbootstrap`) rebuild host/target pieces stage-by-stage, then run final `all-host all-target`.
- Stage start/end rules physically rename build directories, making the active stage appear at canonical names like `gcc`, `bfd`, and `$(TARGET_SUBDIR)`.

Risks and maintenance notes:
- The file is heavily copy-pasted across libs and stages; drift or inconsistent fixes are likely.
- Stage switching relies on many `mv` operations across build directories; interrupted builds can leave the tree in a partially staged state.
- Reconfigure invalidation keys mostly off multilib output; other toolchain/config changes may not force a refresh unless the subtree `Makefile` is absent.
- `stagefeedback-start` copies/link-propagates profiling data (`*.da`) from `prev-*` trees, so PGO flow depends on filesystem layout and tool-generated profile files matching expectations.
- `compare`/`compare3` only compare `*.o` and honor `@compare_exclusions@`; bootstrap correctness here is ABI/object-output oriented rather than full artifact equivalence.
- `LEAN` mode deliberately deletes prior stages, which saves space but disables later comparisons and some recovery paths.
- Autoprofile/autofeedback stages inject extra behavior before recursive `make`, including a CPU-specific helper script and `PERF_DATA=perf.data`; these are important if studying automated profile-guided bootstrap behavior.

Study notes:
- The visible pattern for each runtime is: `configure-*` -> `all-*`/`check-*`/`install-*`/doc/clean wrappers -> optional stage-specific variants.
- The visible pattern for bootstrap is: `*-start` swaps directories in, `*-bubble` rebuilds that stage, `*-end` swaps them back, then `compare` targets validate stage reproducibility.
- If tracing a build failure, first identify whether it is in top-level staging logic, subtree configure invalidation, or the recursive `$(MAKE)` issued inside the target library directory.
