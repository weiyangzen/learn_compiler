## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/py.py`
- Purpose: tiny compatibility shim for projects importing legacy `py.error`/`py.path` after `pylib` removal.
- Important symbols/deps: imports `_pytest._py.error` and `_pytest._py.path`, then injects them into `sys.modules` under `py.error` and `py.path`.
- Integration/risk/study: only works because Python import resolution will prefer a real `py/__init__.py` when installed; mutating `sys.modules` is deliberate but brittle if import order changes.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/pytest/__init__.py`
- Purpose: public API surface for vendored `pytest`, re-exporting core classes, helpers, warnings, and entrypoints.
- Important symbols/deps: bulk imports from `_pytest.*`; `set_trace` aliases `pytestPDB.set_trace`; `__all__` defines supported API; `__getattr__` lazily exposes deprecated `Instance`.
- Integration/risk/study: this file is the compatibility contract for consumers of `import pytest`; changes here affect plugin/runtime imports broadly, and the lazy `Instance` path preserves old callers while surfacing deprecation behavior.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/pytest/__main__.py`
- Purpose: module-mode entrypoint so `python -m pytest` works.
- Important symbols/deps: imports `pytest` and exits with `pytest.console_main()` via `SystemExit`.
- Integration/risk/study: intentionally thin wrapper; all CLI behavior lives in `_pytest.config.console_main`, so failures here usually mean import/bootstrap issues, not CLI logic bugs.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/tomli/__init__.py`
- Purpose: top-level API for vendored `tomli`.
- Important symbols/deps: re-exports `loads`, `load`, and `TOMLDecodeError` from `._parser`; fixes `TOMLDecodeError.__module__` so the exception appears to come from `tomli`.
- Integration/risk/study: version is pinned at `2.0.1`; consumers should treat this as a stable parser facade while implementation details stay in private modules.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/tomli/_parser.py`
- Purpose: full TOML parser implementation producing nested Python dict/list/scalar structures from TOML text or bytes.
- Important symbols/deps: `load`/`loads` are entrypoints; `Flags` tracks immutable/explicit namespaces; `NestedDict` manages nested table creation; parsing is split across `parse_*`, `create_*_rule`, `skip_*`, `suffixed_err`, and `make_safe_parse_float`; depends on regex helpers in `._re` and types in `._types`.
- Integration/risk/study: parser correctness hinges on TOML namespace state rules (`FROZEN`, `EXPLICIT_NEST`) and position tracking; notable risks are high cyclomatic complexity, many string-slicing edge cases, and subtle inline-table/array immutability semantics.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/tomli/_re.py`
- Purpose: regex-based token recognition and conversion for TOML numbers, datetimes, and local times.
- Important symbols/deps: `RE_NUMBER`, `RE_LOCALTIME`, `RE_DATETIME`; converters `match_to_datetime`, `match_to_localtime`, `match_to_number`; `cached_tz()` memoizes timezone objects.
- Integration/risk/study: this is the lexical conversion layer consumed by `_parser.py`; correctness depends on regex ordering and post-validation because regex match alone does not guarantee a valid calendar date/time.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/tomli/_types.py`
- Purpose: shared type aliases for the TOML parser package.
- Important symbols/deps: `ParseFloat`, `Key`, `Pos`.
- Integration/risk/study: minimal, but it documents parser expectations: dotted keys are tuples of strings and parse positions are plain integer offsets.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/typing_extensions.py`
- Purpose: large vendored backport layer that exposes modern typing constructs across older Python runtimes.
- Important symbols/deps: conditionally defines or aliases `Protocol`, `TypedDict`, `Annotated`, `TypeVar`, `ParamSpec`, `TypeVarTuple`, `Unpack`, `TypeAliasType`, `override`, `deprecated`, `dataclass_transform`, many ABC aliases, and runtime helpers like `get_origin`; heavily depends on `typing` private internals and `sys.version_info`.
- Integration/risk/study: this is compatibility infrastructure, not app logic; main risks are reliance on private stdlib APIs (`typing._GenericAlias`, `_SpecialForm`, monkey-patching `_collect_type_vars`/`_check_generic`) and behavior skew across Python versions, so version-gated paths are the key study target.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/zipp/__init__.py`
- Purpose: vendored `zipp` implementation providing a `pathlib`-like interface over ZIP archives.
- Important symbols/deps: helper generators `_ancestry`, `_parents`, `_difference`; `CompleteDirs` and `FastLookup` wrap `zipfile.ZipFile` to synthesize implicit directories and cache lookups; `Path` implements navigation, I/O, globbing, and metadata; uses `py310compat.text_encoding`.
- Integration/risk/study: integration center is `Path`, which mutates incoming `ZipFile.__class__` to a specialized subclass for performance; that mutation and implicit-directory synthesis are the main non-obvious behaviors to understand.

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/zipp/py310compat.py`
- Purpose: compatibility helper for `io.text_encoding`.
- Important symbols/deps: defines fallback lambdas via `eval` to match signature differences before Python 3.10/3.11; exports `text_encoding`.
- Integration/risk/study: tiny but version-sensitive; the `eval` approach is there purely to preserve positional-only signature syntax compatibility.

## `sources/babeltrace/tests/utils/run-in-env.sh.in`
- Purpose: generated test wrapper that loads Babeltrace test environment and runs an arbitrary command inside it.
- Important symbols/deps: sources `@abs_top_builddir@/tests/utils/env.sh`, then executes `"$@"` without `exec` so shell functions from `env.sh` remain available.
- Integration/risk/study: depends on configure-time substitution and on `env.sh` defining helper functions such as `bt-pytest`; if sourcing fails, all downstream test commands fail.

## `sources/babeltrace/tools/check-include-guard.py`
- Purpose: repository hygiene tool to validate or rewrite header include guards to a canonical Babeltrace naming scheme.
- Important symbols/deps: `_make_expected_ig_name()` derives `BABELTRACE_*` from repo-relative paths; `_check_file()` regex-matches top/bottom guard structure and optionally rewrites; `_Oops` carries user-facing failures; `argparse` exposes `--fix`.
- Integration/risk/study: assumes a strict file layout and block-comment/header-guard formatting; regex-based rewriting is effective for house style but fragile on atypical headers.

## `sources/babeltrace/tools/check-include-guards.sh`
- Purpose: bulk driver for `check-include-guard.py` across selected `src` and `tests` headers.
- Important symbols/deps: `find ... -print0 | xargs -P "$(nproc)" ... tools/check-include-guard.py "$@"`; excludes vendored/generated/special-case headers.
- Integration/risk/study: parallelized repository-wide lint step; correctness depends on exclusion list staying aligned with files that intentionally do not follow the standard guard convention.

## `sources/babeltrace/tools/format-cpp.sh`
- Purpose: C++ formatter wrapper enforcing a specific `clang-format` major version and running it over the repo or a subtree.
- Important symbols/deps: `expected_formatter_major_version=19`; `format_cpp()` probes `--version`, validates version string, then `find`s `*.cpp`/`*.hpp` and formats them with `xargs`; honors `FORMATTER`.
- Integration/risk/study: build-tooling guardrail for consistent formatting; version-string matching is intentionally strict and may fail on nonstandard distro packaging names even when the binary is functionally compatible.

## `sources/babeltrace/tools/lint-py.sh`
- Purpose: simple Python lint aggregate script.
- Important symbols/deps: runs `black --diff --check .`, `flake8`, and `isort . --diff --check`; accumulates failures in `exit_code`; `set -x` enables trace logging.
- Integration/risk/study: acts as a CI/local preflight entrypoint; it assumes tool availability in `PATH` and checks the whole tree, so vendored code can affect outcomes unless excluded by tool config elsewhere.

## `sources/babeltrace/tools/shellcheck.sh`
- Purpose: shell script lint runner for all repository `.sh` files.
- Important symbols/deps: `set -eu`; configurable `SHELLCHECK`; finds scripts excluding `.git` and `config/ltmain.sh`; runs `shellcheck -x` from each script’s own directory.
- Integration/risk/study: per-directory `pushd` is important because `-x` follows sourced files relative to the script; output preserves a nonzero aggregate result without aborting on first failure.

## `sources/bcc/.github/actions/build-container/action.yml`
- Purpose: composite GitHub Action that builds a BCC CI container and optionally pushes it.
- Important symbols/deps: inputs define distro/version/nickname/LLVM versions/registry/password/push; uses `docker/login-action@v2` and `docker/build-push-action@v3`; tags images as `${registry}/${repository}:${distro}-${version}`.
- Integration/risk/study: centralizes container build behavior reused by workflows; note that `push` checks compare against string `'true'`, so callers depend on GitHub Actions boolean/string coercion.

## `sources/bcc/.github/scripts/check_links.py`
- Purpose: scheduled CI helper that scans `LINKS.md` for Markdown links and reports broken ones.
- Important symbols/deps: uses `requests.head()` first, falls back to `get()` on HTTP errors, and writes structured outputs to `GITHUB_OUTPUT`; regex extracts `[text](url)` links.
- Integration/risk/study: network-dependent and inherently flaky; no domain-specific exemptions, retry policy, or rate-limit handling, so false positives are possible.

## `sources/bcc/.github/workflows/bcc-test.yml`
- Purpose: main GitHub Actions CI workflow building and testing BCC in Ubuntu and Fedora containerized environments.
- Important symbols/deps: matrix over distro, LLVM versions, build types, and `RW_ENGINE_ENABLED`; uses `paths-filter` to decide whether to rebuild docker images; runs CMake, `make`, C tests, full test suite, and uploads `critical.log`.
- Integration/risk/study: this is the highest-impact CI integration file; it relies on privileged Docker, host kernel mounts, `script` for pseudo-TTY, and environment-variable expansion inside nested shell quoting, so portability/debuggability are the main pain points.

## `sources/bcc/.github/workflows/check_links.yml`
- Purpose: scheduled/manual workflow invoking the broken-link checker and opening a GitHub issue when links fail.
- Important symbols/deps: installs Python 3.10 and `requests`, runs `.github/scripts/check_links.py`, then uses `actions/github-script@v6` to create an issue with the report.
- Integration/risk/study: issue creation depends on workflow outputs being correctly escaped; repeated failures can create duplicate issues because there is no deduplication logic.

## `sources/bcc/.github/workflows/publish-build-containers.yml`
- Purpose: workflow publishing BCC build containers to GHCR on schedule, on `master`, and on PRs touching `docker/build/**`.
- Important symbols/deps: matrix over Ubuntu/Fedora image definitions; delegates actual build/push logic to the local `build-container` composite action with `push: true`.
- Integration/risk/study: despite PR trigger presence, push is still guarded inside the action to avoid registry writes on PRs; scheduled runs keep cached CI environments fresh.

## `sources/bcc/.github/workflows/publish.yml`
- Purpose: optional Docker Hub publishing workflow driven by presence of repository secrets.
- Important symbols/deps: legacy `actions/checkout@v1`; shell step sets `DOCKER_PUBLISH` via deprecated `::set-output`; build/publish uses `elgohr/Publish-Docker-Github-Action@v5`.
- Integration/risk/study: clearly older automation; deprecated GitHub Actions patterns and old action versions are the main maintenance risk.

## `sources/bcc/.travis.yml`
- Purpose: legacy Travis CI config for helper checks and Python linting on Python 2.7/3.7.
- Important symbols/deps: matrix entries run `check-helpers.sh`, style checks, and restricted `flake8` fatal-error subsets.
- Integration/risk/study: historical CI rather than current primary pipeline; useful for understanding older Python support expectations, especially Python 2.7 compatibility.

## `sources/bcc/CMakeLists.txt`
- Purpose: top-level BCC build orchestration defining project options, dependency discovery, submodule bootstrap, compiler settings, and subdirectory layout.
- Important symbols/deps: options such as `ENABLE_LLVM_NATIVECODEGEN`, `ENABLE_CLANG_JIT`, `ENABLE_USDT`, `ENABLE_TESTS`, `ENABLE_LIBDEBUGINFOD`; invokes custom find modules, LLVM/clang discovery, git submodule updates, install prefix defaults, and `add_subdirectory(...)`.
- Integration/risk/study: this is the build system control plane; notable risks are side-effectful `git config --global safe.directory`, configure-time submodule updates, many version-gated LLVM/clang assumptions, and feature coupling around `ENABLE_CLANG_JIT`.

## `sources/bcc/cmake/CmakeUninstall.cmake.in`
- Purpose: generated uninstall script removing files recorded in CMake install manifests.
- Important symbols/deps: `UninstallManifest()` reads manifest lines, removes each file via `cmake -E remove`, and errors on removal failure; invoked for both main and Python install manifests.
- Integration/risk/study: depends entirely on manifest correctness; it only removes files, not empty directories or side effects created outside install manifests.

## `sources/bcc/cmake/FindCompilerFlag.cmake`
- Purpose: configure-time feature checks for compiler/linker flags and libc functionality.
- Important symbols/deps: probes `-no-pie` support when `ENABLE_NO_PIE` is on, storing `COMPILER_NOPIE_FLAG`; separately checks `reallocarray()` availability into `HAVE_REALLOCARRAY_SUPPORT`.
- Integration/risk/study: these results feed later compilation decisions; the file is narrow but ABI-relevant because `reallocarray` capability influences vendored `libbpf` compatibility.

## `sources/bcc/cmake/FindKernelHeaders.cmake`
- Purpose: locate kernel headers matching the running kernel release.
- Important symbols/deps: `uname -r` sets `KERNEL_RELEASE`; `find_path` searches common Red Hat and Debian header roots; exports `KERNELHEADERS_INCLUDE_DIRS` and `KERNELHEADERS_FOUND`.
- Integration/risk/study: only checks a small set of layouts and selects `include/generated/uapi`; good enough for common distros, but custom kernels/container environments may fail discovery.

## `sources/bcc/cmake/FindLibBpf.cmake`
- Purpose: locate system `libbpf` headers and shared/static libraries when using packaged libbpf instead of the submodule.
- Important symbols/deps: populates `LIBBPF_INCLUDE_DIR`, `LIBBPF_LIBRARIES`, `LIBBPF_STATIC_LIBRARIES`, and `LIBBPF_FOUND`; searches standard include/lib paths and environment overrides.
- Integration/risk/study: build choice between submodule and system package flows through this file; the temporary `PATHS` list is overloaded with library results, which is slightly awkward but sufficient for `FIND_PACKAGE_HANDLE_STANDARD_ARGS`.

## `sources/bcc/cmake/FindLibDebuginfod.cmake`
- Purpose: detect `libdebuginfod` and enable related compile-time support.
- Important symbols/deps: exports `LIBDEBUGINFOD_INCLUDE_DIRS`, `LIBDEBUGINFOD_LIBRARIES`, `LIBDEBUGINFOD_FOUND`; adds `-DHAVE_LIBDEBUGINFOD` when found and `ENABLE_LIBDEBUGINFOD` is on.
- Integration/risk/study: integration is compile-definition based; optional feature toggling is clean, but consumers need to guard runtime use on the same build-time capability.

## `sources/bcc/cmake/FindLibElf.cmake`
- Purpose: detect `libelf` and probe API details needed by BCC.
- Important symbols/deps: finds include/lib locations, sets `LIBELF_FOUND`, and compile-checks `elf_getshdrstrndx` into `ELF_GETSHDRSTRNDX`.
- Integration/risk/study: the extra symbol probe handles API variation across libelf versions, which matters for source compatibility and downstream conditional compilation.

## `sources/bcc/cmake/FindLibLzma.cmake`
- Purpose: locate `liblzma` and turn on related support.
- Important symbols/deps: `LIBLZMA_INCLUDE_DIRS`, `LIBLZMA_LIBRARIES`, `LIBLZMA_FOUND`; defines `HAVE_LIBLZMA` when found.
- Integration/risk/study: straightforward optional dependency hook; like other find modules, assumes standard library layout plus env overrides.

## `sources/bcc/cmake/FindLuaJIT.cmake`
- Purpose: locate LuaJIT headers and libraries for Lua-related BCC components.
- Important symbols/deps: searches common prefixes and suffixes for `lua.h` and LuaJIT archives/shared libs; on Unix links `m` and `dl` in addition to LuaJIT.
- Integration/risk/study: older style CMake module with broad path heuristics; main risk is distro naming/layout variation and preference for specific library filenames.

## `sources/bcc/cmake/GetGitRevisionDescription.cmake`
- Purpose: reusable CMake helpers to derive git HEAD/hash/tag metadata and force reconfigure when git state changes.
- Important symbols/deps: `get_git_head_revision`, `git_describe`, `git_get_exact_tag`; copies `.git/HEAD` and related refs into the build tree and executes `git describe`.
- Integration/risk/study: feeds versioning logic in `version.cmake`; careful about reconfigure triggers, but assumes a git checkout and can degrade to `*-NOTFOUND` sentinels.

## `sources/bcc/cmake/GetGitRevisionDescription.cmake.in`
- Purpose: internal generated helper used by `GetGitRevisionDescription.cmake` to resolve HEAD refs into a concrete hash.
- Important symbols/deps: reads copied `HEAD`, handles both named branch and detached HEAD states, and copies the relevant ref/log file into build metadata.
- Integration/risk/study: implementation detail of git-version discovery; useful to study when version detection behaves oddly in worktrees or unusual `.git` layouts.

## `sources/bcc/cmake/bump_version.cmake`
- Purpose: generates packaging/build artifacts from `.in` templates using current CMake variables.
- Important symbols/deps: `configure_file` calls for Dockerfiles, RPM spec files, and `scripts/build-deb.sh`.
- Integration/risk/study: pure templating step; changes to version variables or template placeholders propagate here into packaging outputs.

## `sources/bcc/cmake/clang_libs.cmake`
- Purpose: derive the LLVM/clang library link set based on build mode and detected LLVM version/features.
- Important symbols/deps: builds `llvm_libs`, `clang_libs`, `clang_lib_exclude_flags`, and `llvm_lib_exclude_flags`; uses `llvm_map_components_to_libnames` and appends version-specific components like `windowsdriver`, `frontendhlsl`, `frontenddriver`, `libclangAPINotes`.
- Integration/risk/study: ABI/link correctness depends heavily on this file; order-sensitive static linking and LLVM-version branching are the main areas to audit when link failures appear.

## `sources/bcc/cmake/static_libstdc++.cmake`
- Purpose: opportunistically enables `-static-libstdc++` when statically linking clang/LLVM with supported GCC.
- Important symbols/deps: detects static `libclangBasic`, GCC version, and local `libstdc++.a`; appends to `CMAKE_SHARED_LINKER_FLAGS`.
- Integration/risk/study: targeted linkage optimization for deployment portability; behavior is compiler/linker-environment sensitive and intentionally narrow.

## `sources/bcc/cmake/version.cmake`
- Purpose: computes BCC revision/version variables from git tags and hashes.
- Important symbols/deps: uses `get_git_head_revision`, `git_describe`, `git_get_exact_tag`; sets `REVISION`, `REVISION_LAST`, and parsed `REVISION_MAJOR/MINOR/PATCH`.
- Integration/risk/study: packaging and version banners depend on this; fallback behavior when no valid tag exists is explicit, but tag format must match expected `vX.Y.Z` style for clean parsing.

## `sources/bcc/examples/CMakeLists.txt`
- Purpose: top-level example build/install selector for Python, C++, Lua, networking, and tracing examples.
- Important symbols/deps: installs `hello_world.py`; conditionally adds subdirectories based on `ENABLE_CLANG_JIT` and `ENABLE_USDT`.
- Integration/risk/study: examples are feature-gated to match build capabilities, so this file mirrors high-level capability partitioning of the main project.

## `sources/bcc/examples/cgroupid/Makefile`
- Purpose: standalone build recipe for the `cgroupid` utility.
- Important symbols/deps: `gcc -Wall -static -o cgroupid cgroupid.c`.
- Integration/risk/study: deliberately outside CMake; static linking improves portability but may fail on systems lacking static libc pieces.

## `sources/bcc/examples/cgroupid/cgroupid.c`
- Purpose: small utility that resolves a cgroup v2 directory to its kernel cgroup ID.
- Important symbols/deps: custom `struct cgid_file_handle` matches expected `name_to_handle_at` output; `get_cgroupid()` verifies `CGROUP2_SUPER_MAGIC`, reads an 8-byte file handle, and returns the embedded `uint64_t`; CLI supports `number` and `hex`.
- Integration/risk/study: tightly coupled to Linux kernel/file-handle ABI details and cgroup v2 only; hard exits on errors and assumes handle size `8`, which is the key portability assumption.

## `sources/bcc/examples/cpp/CGroupTest.cc`
- Purpose: BCC C++ example tracing `vfs_open` only for tasks inside a specified cgroup.
- Important symbols/deps: embedded BPF uses `BPF_CGROUP_ARRAY(cgroup, 1)` and `cgroup.check_current_task(0)`; userspace uses `ebpf::BPF`, `get_cgroup_array`, and `attach_kprobe`, then streams `trace_pipe`.
- Integration/risk/study: demonstrates cgroup map integration rather than robust tooling; requires cgroup v2 path correctness and kernel debug tracing availability.

## `sources/bcc/examples/cpp/CMakeLists.txt`
- Purpose: build recipe for all C++ examples.
- Important symbols/deps: sets include paths for generated headers, BCC API, LLVM, and either vendored or packaged libbpf headers; builds every `*.cc`; links `bcc-static` or `bcc-shared`; optional install via `INSTALL_CPP_EXAMPLES`.
- Integration/risk/study: this is the integration hub for example binaries; `file(GLOB EXAMPLES *.cc)` is convenient but can hide accidental source pickup.

## `sources/bcc/examples/cpp/CPUDistribution.cc`
- Purpose: samples scheduler switches to accumulate per-CPU execution time over a fixed interval.
- Important symbols/deps: BPF maps `pid_to_cpu`, `pid_to_ts`, `cpu_time`; kprobe on `finish_task_switch`; userspace reads `cpu_time` hash and prints milliseconds per core.
- Integration/risk/study: demonstrates stateful BPF hash-map accounting; timing only covers observed switch intervals and can miss edge conditions around task lifetime/start state.

## `sources/bcc/examples/cpp/FollyRequestContextSwitch.cc`
- Purpose: USDT example tracing Folly `request_context_switch_before` probes from a binary or PID.
- Important symbols/deps: embedded BPF reads two USDT arguments into `event_t` and emits to `BPF_PERF_OUTPUT(events)`; userspace sets up `ebpf::USDT`, `attach_usdt_all`, perf-buffer polling, and signal-driven cleanup.
- Integration/risk/study: depends on the target binary exposing the exact provider/probe name and argument ABI; userspace manually heap-allocates `ebpf::BPF`, which keeps lifecycle explicit but simplistic.

## `sources/bcc/examples/cpp/HelloWorld.cc`
- Purpose: minimal “hello world” BCC C++ example tracing a clone syscall once.
- Important symbols/deps: BPF program prints via `bpf_trace_printk`; userspace resolves syscall name with `get_syscall_fnname("clone")`, attaches a kprobe, reads `trace_pipe`, prints `LIBBCC_VERSION`, then detaches.
- Integration/risk/study: classic onboarding example; useful to study BCC bootstrap flow, though `trace_pipe` output and syscall naming vary by kernel/arch.

## `sources/bcc/examples/cpp/KFuncExample.cc`
- Purpose: example using newer kfunc/kretfunc tracing support on `__x64_sys_openat`.
- Important symbols/deps: embedded `KFUNC_PROBE` and `KRETFUNC_PROBE` submit filename/fd events to a perf buffer; userspace loads tracing programs with `BPF_PROG_TYPE_TRACING` and attaches them using `bpf_attach_kfunc`.
- Integration/risk/study: hard-coded to x86_64 syscall symbol naming and requires kernel support for kfunc tracing; unlike classic kprobes, explicit `load_func`/attach flow exposes lower-level BPF API usage.

## `sources/bcc/examples/cpp/KModRetExample.cc`
- Purpose: example of `BPF_MODIFY_RETURN`/kfunc modify-ret behavior and a non-modifying security hook attachment.
- Important symbols/deps: BPF arrays `target_pid`, `fname_table`, `count`; `KMOD_RET(__x64_sys_openat, ...)` forces `-EINVAL` for the target process and captures filename; `KMOD_RET(security_file_open, ...)` counts calls without modifying return; userspace loads with `BPF_F_SLEEPABLE` where needed and validates observed effects.
- Integration/risk/study: strongly kernel-ABI/version dependent and x86_64-specific; the study value is in contrasting “modify return” versus “observe-only” semantics with the same attachment mechanism.

## `sources/bcc/examples/cpp/LLCStat.cc`
- Purpose: measures LLC reference/miss sampling and reports per-process, per-CPU hit ratios.
- Important symbols/deps: BPF perf-event handlers update `ref_count` and `miss_count` hashes keyed by `(cpu,pid,comm)`; userspace attaches hardware perf events, sleeps, detaches, then joins both tables to compute hit rate.
- Integration/risk/study: relies on hardware PMU event availability and sampling semantics; hit ratio is derived from sampled counts, not exact instruction-level accounting.

## `sources/bcc/examples/cpp/RandomRead.cc`
- Purpose: raw-tracepoint example monitoring `urandom_read`, optionally filtered by cgroup and with configurable memlock handling.
- Important symbols/deps: BPF raw tracepoint handler reads `got_bits` from `ctx->args[0]`, emits perf events, and optionally checks `BPF_CGROUP_ARRAY`; userspace toggles `allow_rlimit`, optionally sets a strict `RLIMIT_MEMLOCK`, attaches `urandom_read`, opens a perf buffer, and calls `free_bcc_memory()`.
- Integration/risk/study: shows several BCC runtime knobs at once; the cgroup filter is compile-flag driven (`-DCGROUP_FILTER=1`), and freeing BCC memory after setup is a notable long-running-tool pattern.

## `sources/bcc/examples/cpp/RecordMySQLQuery.cc`
- Purpose: uprobe example recording MySQL queries by instrumenting `mysqld`’s `alloc_query` symbol.
- Important symbols/deps: embedded BPF stores `(timestamp,pid,query)` as the hash key in `queries`; userspace attaches the mangled C++ symbol `_Z11alloc_queryP3THDPKcj`, sleeps, sorts offline table entries by timestamp, prints, and detaches.
- Integration/risk/study: symbol name and argument ABI are MySQL-build dependent; using the whole record as the hash key means duplicate identical queries at identical timestamps are the only collisions, which is acceptable for demo purposes.

## `sources/bcc/examples/cpp/SkLocalStorageIterator.cc`
- Purpose: demonstrates BPF iterator support over a socket local storage map.
- Important symbols/deps: embedded BPF defines the iterator context struct manually, uses `BPF_SK_STORAGE` and `BPF_ITER(bpf_sk_storage_map)` to emit `info_t` records via `bpf_seq_write`; userspace creates sockets, populates storage, loads the iterator program, attaches with `bcc_iter_attach`, then reads binary records from the iterator FD.
- Integration/risk/study: tightly coupled to kernel iterator ABI and local-storage support; manual record-buffer handling with `leftover` is the main implementation detail to inspect.

## `sources/bcc/examples/cpp/TCPSendStack.cc`
- Purpose: summarizes stack traces for `tcp_sendmsg` call sites.
- Important symbols/deps: BPF uses `BPF_STACK_TRACE` and `BPF_HASH(counts, struct stack_key_t, uint64_t)` with both kernel and user stack IDs; userspace detaches after a timed run, sorts counts, resolves symbols through the stack table, and reports lost stacks.
- Integration/risk/study: highlights BCC stack-trace dedup workflow; stack-ID errors and table collisions are expected operational cases, so the lost-stack accounting is an important study point.

## `sources/bcc/examples/cpp/TaskIterator.cc`
- Purpose: example of the generic BPF task iterator dumping all threads.
- Important symbols/deps: embedded BPF defines `struct bpf_iter__task` manually and writes `(tid,comm)` records using `bpf_seq_write`; userspace loads the tracing program, attaches with `bcc_iter_attach`, creates an iterator FD, and decodes streamed records.
- Integration/risk/study: another iterator ABI demo; like the socket-storage iterator, it assumes record boundaries may split across reads and handles leftovers explicitly.

## `sources/bcc/examples/cpp/UseExternalMap.cc`
- Purpose: shows how BCC C++ can consume a map created externally to the BPF object, similar to a pinned map workflow.
- Important symbols/deps: userspace creates an array map with `bcc_create_map`, injects it into a custom `TableStorage` as `control`, then loads BPF that declares `BPF_TABLE("extern", ...)`; tracing logic on `sched:sched_switch` only counts when `control[0] == 1`.
- Integration/risk/study: valuable integration example for non-self-owned maps; the key concept is pre-populating `TableStorage` so BCC resolves the external map name during `init()`.

## `sources/bcc/examples/cpp/pyperf/CMakeLists.txt`
- Purpose: build recipe for the `PyPerf` C++ example tool.
- Important symbols/deps: includes BCC and vendored libbpf UAPI headers; builds `PyPerf` from multiple translation units including `Py36Offsets.cc`; links `bcc-static` by default and `bcc-shared` when using packaged libbpf.
- Integration/risk/study: links `bcc-static` unconditionally and then conditionally links again, which is harmless but redundant and worth noticing.

## `sources/bcc/examples/cpp/pyperf/Py36Offsets.cc`
- Purpose: hard-coded CPython 3.6 object layout offsets for Python stack profiling.
- Important symbols/deps: exports `kPy36OffsetConfig` containing offsets for `PyObject`, `PyTypeObject`, `PyThreadState`, `PyFrameObject`, `PyCodeObject`, tuple internals, and string layout.
- Integration/risk/study: this is ABI-sensitive data, not logic; correctness depends on exact CPython 3.6 memory layout assumptions, so it is the first place to audit when profiler output is wrong on different Python builds.

## `sources/bcc/examples/cpp/pyperf/PyPerf.cc`
- Purpose: CLI front-end for the Python profiler example.
- Important symbols/deps: hand-rolled argument parsing for sample rate, duration, verbosity, and booleans controlling output fields; initializes `PyPerfUtil`, configures logging, and uses `PyPerfDefaultPrinter` as the reporting sink.
- Integration/risk/study: orchestration is intentionally small and delegates profiling to other `pyperf` components; parsing is simple but positional and unforgiving, so user-facing robustness is limited.
