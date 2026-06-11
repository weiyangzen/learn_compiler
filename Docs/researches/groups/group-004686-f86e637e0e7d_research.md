## `sources/bpftool/src/map.c`
- Purpose: Implements `bpftool map` subcommands for listing, dumping, updating, creating, pinning, freezing, and element-level access across many BPF map types.
- Important symbols/configuration: `map_is_per_cpu()`, `map_is_map_of_maps()`, `map_type_from_str()`, `parse_elem()`, `map_dump()`, `do_create()`, and the `cmds[]` dispatch table. BTF-aware formatting flows through `get_map_kv_btf()`, `do_dump_btf()`, and `print_key_value()`.
- Dependencies/integration: Heavy libbpf use (`bpf_map_*`, BTF APIs, perf/ring helpers via other commands), shared CLI/global state from `main.h` (`json_output`, `json_wtr`, fd parsers, pinned/ref tables), and `json_writer`.
- Risks and study notes: Per-CPU values require rounded CPU-stride allocation/copying; map-of-maps and prog-array values are parsed as FDs, not raw bytes; output logic has parallel JSON/plain/BTF paths to keep aligned; lifetime handling is subtle because helper functions sometimes `close(fd)` internally and some callers close again.

## `sources/bpftool/src/map_perf_ring.c`
- Purpose: Backs `bpftool map event_pipe`, streaming events from a `BPF_MAP_TYPE_PERF_EVENT_ARRAY`.
- Important symbols/configuration: `MMAP_PAGE_CNT`, `struct event_pipe_ctx`, `print_bpf_output()`, `do_event_pipe()`. Uses `perf_buffer__new_raw()` with `PERF_SAMPLE_RAW | PERF_SAMPLE_TIME`.
- Dependencies/integration: Consumes parsed map FDs from common helpers, requires libbpf perf-buffer support, and shares JSON/plain output machinery.
- Risks and study notes: `cpu` and `index` must be supplied together for single-source mode; callback interprets the record buffer as either `perf_event_sample` or `perf_event_lost` based on `header.type`; only valid for perf event array maps.

## `sources/bpftool/src/net.c`
- Purpose: Implements `bpftool net` for showing network BPF attachments and attaching/detaching XDP/TCX programs.
- Important symbols/configuration: `enum net_attach_type`, `attach_type_strings[]`, `parse_attach_type()`, `netlink_open()/recv()`, `do_attach()`, `do_detach()`, `do_show()`, and netfilter sorting via `netfilter_link_compar()`.
- Dependencies/integration: Mixes libbpf attachment/query APIs with raw rtnetlink enumeration and the formatting helpers in `netlink_dumper.*`; uses `do_xdp_dump()` and `do_filter_dump()` for concrete output.
- Risks and study notes: Netlink parsing is manual and sequence/pid-checked; attach semantics differ by mode (`overwrite` only for XDP, `prepend` only for TCX); `do_detach()` passes `NULL` as the overwrite bool to an integer parameter, relying on `0`.

## `sources/bpftool/src/netlink_dumper.c`
- Purpose: Shared formatting/parsing helpers for XDP and tc-bpf netlink payloads.
- Important symbols/configuration: `do_xdp_dump_one()`, `do_bpf_dump_one_act()`, `do_bpf_filter_dump()`, `do_filter_dump()`, plus `xdp_dump_prog_id()` for uniform mode/id emission.
- Dependencies/integration: Depends on libbpf netlink attribute helpers and output macros from `netlink_dumper.h`; called from `net.c`.
- Risks and study notes: Only `kind == "bpf"` tc filters/actions are surfaced; JSON/plain branching is largely macro-driven, so formatting changes should be checked in both modes.

## `sources/bpftool/src/netlink_dumper.h`
- Purpose: Macro layer that abstracts JSON vs plain-text emission for net attachment dumping.
- Important symbols/configuration: `NET_START_OBJECT`, `NET_START_ARRAY`, `NET_DUMP_UINT`, `NET_DUMP_STR`, and related nested/final variants.
- Dependencies/integration: Relies on global `json_output` and `json_wtr`; included by `net.c` and `netlink_dumper.c`.
- Risks and study notes: These macros emit control-flow braces directly; misuse can make code structure harder to reason about and can hide output asymmetries between text and JSON.

## `sources/bpftool/src/perf.c`
- Purpose: Implements `bpftool perf show/list`, scanning `/proc/*/fd` for perf-event-backed BPF attachments.
- Important symbols/configuration: `has_perf_query_support()`, `show_proc()`, `print_perf_json()`, `print_perf_plain()`, and cached `perf_query_supported`.
- Dependencies/integration: Uses `bpf_task_fd_query()` and procfs traversal; output is independent of map/prog modules except for shared CLI globals.
- Risks and study notes: Feature detection relies on a failing probe expecting `ENOTSUPP`; large `/proc` walks can be expensive; only recognized `fd_type` cases are rendered meaningfully.

## `sources/bpftool/src/pids.c`
- Purpose: Builds and emits “which PIDs reference this BPF object?” tables for programs/maps/links/BTF objects.
- Important symbols/configuration: Public helpers `build_obj_refs_table()`, `delete_obj_refs_table()`, `emit_obj_refs_plain()`, `emit_obj_refs_json()`. Skeleton-backed path uses `add_ref()` and `pid_iter_bpf`.
- Dependencies/integration: Integrated into `map.c` and `prog.c` via shared `refs_table`; optionalized by `BPFTOOL_WITHOUT_SKELETONS`.
- Risks and study notes: Without skeleton support it degrades to `-ENOTSUP`; duplicate PID suppression is per object ID only; iterator loading intentionally suppresses libbpf noise unless verifier logs are enabled.

## `sources/bpftool/src/prog.c`
- Purpose: Core implementation of `bpftool prog` for show/dump/load/pin/attach/detach/run/profile/tracelog and loader-based workflows.
- Important symbols/configuration: `enum dump_mode`, `prep_prog_info()`, `prog_dump()`, `load_with_options()`, `do_run()`, `do_profile()`, `try_loader()`, `show_prog_metadata()`, and `cmds[]`.
- Dependencies/integration: Very broad integration with libbpf program/BTF/object APIs, `xlated_dumper`, loader/signing helpers, pinned/ref tables, and optional profiler skeletons.
- Risks and study notes: This file multiplexes many responsibilities; multi-pass `bpf_prog_get_info_by_fd()` sizing is critical for dumps; map replacement during load is index/name-sensitive; metadata extraction assumes a `.rodata` array map with BTF datasec layout; profile mode depends on attach-target BTF and per-CPU perf events.

## `sources/bpftool/src/sign.c`
- Purpose: Signs loader-generated program instruction blobs using OpenSSL CMS and optionally registers the signing cert in the session keyring.
- Important symbols/configuration: `read_private_key()`, `read_x509()`, `register_session_key()`, `bpftool_prog_sign()`, `DISPLAY_OSSL_ERR`.
- Dependencies/integration: Used from `prog.c` loader path; depends on OpenSSL EVP/CMS/X509 APIs and Linux `add_key`.
- Risks and study notes: Certificate parsing autodetects PEM vs DER heuristically from first bytes; signature buffer sizing is caller-provided; error reporting is best-effort through OpenSSL’s error queue.

## `sources/bpftool/src/skeleton/pid_iter.bpf.c`
- Purpose: eBPF iterator program that walks task file descriptors and emits object reference records.
- Important symbols/configuration: `obj_type` rodata selector, `get_obj_id()`, `get_bpf_cookie()`, and `SEC("iter/task_file") int iter(...)`.
- Dependencies/integration: Consumed by the userspace code in `pids.c`; relies on CO-RE against kernel file/object structures and exported `*_fops` ksyms.
- Risks and study notes: Link cookie extraction only works for perf-event links and only when the enum value exists; file-op matching is kernel-structure dependent, hence the CO-RE local type mirrors.

## `sources/bpftool/src/skeleton/pid_iter.h`
- Purpose: Shared ABI struct between the iterator BPF program and userspace reader.
- Important symbols/configuration: `struct pid_iter_entry` with `id`, `pid`, `bpf_cookie`, `has_bpf_cookie`, and `comm[16]`.
- Dependencies/integration: Included by both `pid_iter.bpf.c` and `pids.c`.
- Risks and study notes: Layout must stay exactly synchronized across kernel/userspace compilation units; comment explicitly says enum/object definitions must match `main.h`.

## `sources/bpftool/src/skeleton/profiler.bpf.c`
- Purpose: eBPF fentry/fexit profiler that snapshots hardware perf counters on entry and accumulates deltas on exit.
- Important symbols/configuration: Maps `events`, `fentry_readings`, `accum_readings`, `counts`; rodata `num_cpu`/`num_metric`; `fentry_XXX`, `fexit_XXX`, and `fexit_update_maps()`.
- Dependencies/integration: Loaded and parameterized by `prog.c` profile mode; relies on `bpf_perf_event_read_value()`.
- Risks and study notes: Hard cap `MAX_NUM_METRICS 4` must match userspace limits; key layout for `events` is `cpu + metric * num_cpu`; missing reads silently return `0`, favoring robustness over strict diagnostics.

## `sources/bpftool/src/struct_ops.c`
- Purpose: Implements `bpftool struct_ops` for enumerating, dumping, registering, and unregistering `BPF_MAP_TYPE_STRUCT_OPS` maps.
- Important symbols/configuration: `get_btf_vmlinux()`, `get_kern_struct_ops_name()`, `map_info_alloc()`, `get_next_struct_ops_map()`, `do_search()/do_one_id()`, `__do_dump()`, `do_register()`.
- Dependencies/integration: Depends heavily on kernel BTF availability and libbpf struct_ops attach APIs; uses BTF dumping to print both `bpf_map_info` and concrete struct-ops values.
- Risks and study notes: `struct bpf_map_info` is sized from kernel BTF, not compile-time headers, to stay forward-compatible; register path treats link-backed and non-link-backed struct_ops differently; global cached `btf_vmlinux` is freed only in `do_struct_ops()`.

## `sources/bpftool/src/token.c`
- Purpose: Implements `bpftool token show/list`, reading delegated BPF token policy from bpffs mount options.
- Important symbols/configuration: `sets[]` mapping mount-option keys to output headers, `has_delegate_options()`, `get_delegate_value()`, and `show_token_info_*()`.
- Dependencies/integration: Reads `/proc/mounts` via `mntent.h`; purely userspace parsing with shared JSON/plain output.
- Risks and study notes: Token values are parsed by destructive `strtok_r()` on duplicated mount option strings; output reflects mount options only, not dynamic kernel state beyond mounts.

## `sources/bpftool/src/tracelog.c`
- Purpose: Implements continuous trace pipe streaming for `bpftool tracelog`.
- Important symbols/configuration: `get_tracefs_pipe()`, `validate_tracefs_mnt()`, global `trace_pipe_fd`/`buff`, and signal cleanup via `exit_tracelog()`.
- Dependencies/integration: Uses tracefs mount discovery/mounting helpers from `main.h`; shared by `prog.c` when delegating default tracelog behavior.
- Risks and study notes: Reads indefinitely until signal or error; JSON mode emits raw trace lines as strings; mount fallback depends on `block_mount` policy and can mutate system state.

## `sources/bpftool/src/xlated_dumper.c`
- Purpose: Disassembles translated BPF instructions into JSON, plain text, and graph-label friendly forms.
- Important symbols/configuration: `kernel_syms_load()/search()`, print callbacks (`print_insn*`), `print_call()`, `print_imm()`, `dump_xlated_json()`, `dump_xlated_plain()`, `dump_xlated_for_graph()`.
- Dependencies/integration: Used by `prog.c`; depends on `/proc/kallsyms`, libbpf’s instruction printer callbacks, BTF line/function info, and `disasm.h`.
- Risks and study notes: Symbol resolution degrades when `kptr_restrict` hides addresses; 64-bit immediate instructions are treated as double-width and skipped on the second slot; graph formatting escapes a limited special-character set manually.

## `sources/bpftool/src/xlated_dumper.h`
- Purpose: Declares disassembly support data structures and APIs.
- Important symbols/configuration: `struct kernel_sym`, `struct dump_data`, and the `dump_xlated_*` plus kernel symbol helper declarations.
- Dependencies/integration: Shared contract between `prog.c` and `xlated_dumper.c`.
- Risks and study notes: `dump_data` bundles both symbol and BTF/function-line metadata, so callers must populate only the fields their output mode needs.

## `sources/bpftrace/.devcontainer/devcontainer.json`
- Purpose: Defines a VS Code devcontainer for bpftrace contributors.
- Important symbols/configuration: Builds from local `Dockerfile`, installs `direnv`, `clangd`, and CMake Tools extensions, then runs `nix develop -c true && direnv allow`.
- Dependencies/integration: Assumes Nix + direnv-based local workflow.
- Risks and study notes: `postStartCommand` mutates direnv trust automatically; no explicit container features or mounts are defined here.

## `sources/bpftrace/.github/FUNDING.yml`
- Purpose: GitHub funding metadata.
- Important symbols/configuration: `open_collective: bpftrace`.
- Dependencies/integration: Consumed by GitHub UI only.
- Risks and study notes: No build/runtime impact.

## `sources/bpftrace/.github/ISSUE_TEMPLATE/config.yml`
- Purpose: GitHub issue template configuration.
- Important symbols/configuration: Enables blank issues and points support requests to GitHub Discussions.
- Dependencies/integration: Repository hosting metadata only.
- Risks and study notes: No code-path impact.

## `sources/bpftrace/.github/actions/configure_kvm/action.yml`
- Purpose: Composite GitHub Action that relaxes `/dev/kvm` permissions on runners when KVM exists.
- Important symbols/configuration: Writes a udev rule with mode `0666`, reloads rules, triggers the `kvm` node.
- Dependencies/integration: Used by CI workflows before VM-backed testing.
- Risks and study notes: Requires `sudo`; assumes GitHub runner policy permits udev changes; intentionally no-ops when `/dev/kvm` is absent.

## `sources/bpftrace/.github/codeql/codeql-config.yml`
- Purpose: CodeQL configuration exclusions.
- Important symbols/configuration: Ignores `tests/runtime/engine/cmake_vars.py` and vendored `libbpf`.
- Dependencies/integration: Referenced by the CodeQL workflow.
- Risks and study notes: Excluding `libbpf` avoids third-party noise but also skips findings there.

## `sources/bpftrace/.github/include/ci.py`
- Purpose: Main CI orchestrator script for configure/build/test/fuzz workflows under Nix.
- Important symbols/configuration: Env-driven knobs (`NIX_TARGET`, `RUN_TESTS`, `BUILD_ASAN`, etc.), `shell()`, `configure()`, `build()`, `test_one()`, `run_with_kernel()`, `fuzz()`, `test()`, `main()`.
- Dependencies/integration: Wraps `nix develop`, optional `sudo`, optional `vmtest`, and repo-local test scripts; used directly by `ci.yml`.
- Risks and study notes: Environment is intentionally scrubbed before invoking commands inside Nix; root escalation preserves only selected vars; output folding behavior differs in CI vs local runs.

## `sources/bpftrace/.github/include/static.sh`
- Purpose: Builds and smoke-tests a mostly static bpftrace binary inside a Docker image.
- Important symbols/configuration: `IMAGE=bpftrace-static`, `BUILD_DIR=build-static`, static CMake config, `ldd` validation against expected musl-only dependencies.
- Dependencies/integration: Used by `static.yml`; depends on `docker/Dockerfile.static`.
- Risks and study notes: The validation explicitly tolerates dynamic musl loader/libc only; script assumes GNU `diff`, `awk`, and `ldd` behavior.

## `sources/bpftrace/.github/workflows/binary.yml`
- Purpose: Builds Nix appimage artifacts and uploads them for pushes/releases.
- Important symbols/configuration: Matrix over `ubuntu-latest` and `ubuntu-24.04-arm`, `nix build .?submodules=1#appimage`, upload gated off for PRs.
- Dependencies/integration: Uses Nix installer and FlakeHub cache actions.
- Risks and study notes: Pull requests only validate build, not artifact publication.

## `sources/bpftrace/.github/workflows/bpftrace-tidy.yml`
- Purpose: Runs repo formatter checks for `.bt` files on pull requests.
- Important symbols/configuration: Calls `./scripts/bpftrace_tidy.sh`.
- Dependencies/integration: Nix-based environment setup.
- Risks and study notes: PR-only; no auto-fix in workflow.

## `sources/bpftrace/.github/workflows/ci.yml`
- Purpose: Main matrix CI for formatting, multi-LLVM build/test, fuzzing, sanitizer, VM-kernel, and AOT scenarios.
- Important symbols/configuration: Large `matrix.env`, `continue-on-error: true` on `build_test`, KVM config action, module loading, `./.github/include/ci.py`.
- Dependencies/integration: Central workflow tying together Nix, KVM, vmtest, test scripts, and matrix env vars consumed by `ci.py`.
- Risks and study notes: Some test suites are selectively filtered/disabled per matrix entry; `continue-on-error` means failures need explicit inspection.

## `sources/bpftrace/.github/workflows/clang-tidy.yml`
- Purpose: Runs C++ clang-tidy analysis on pull requests.
- Important symbols/configuration: Calls `./scripts/clang_tidy.sh`.
- Dependencies/integration: Nix environment plus cache actions.
- Risks and study notes: Separate from normal CI, so lint failures are isolated.

## `sources/bpftrace/.github/workflows/codeql.yml`
- Purpose: Runs scheduled/on-push CodeQL for both Python and C++.
- Important symbols/configuration: Matrix on `language: [python, cpp]`, custom config file, explicit configure/build steps for C++.
- Dependencies/integration: Uses GitHub CodeQL actions and repo `codeql-config.yml`.
- Risks and study notes: C++ analysis builds via Nix in a separate build dir; recursive submodules are checked out.

## `sources/bpftrace/.github/workflows/distros.yml`
- Purpose: Smoke-builds Docker images for multiple distro Dockerfiles.
- Important symbols/configuration: Matrix over Alpine, Debian, Fedora, openSUSE, Ubuntu Dockerfiles.
- Dependencies/integration: Plain `docker build`.
- Risks and study notes: `continue-on-error: true`; primarily compatibility coverage, not functional testing.

## `sources/bpftrace/.github/workflows/flakehub.yml`
- Purpose: Publishes tagged releases to FlakeHub.
- Important symbols/configuration: Trigger on semver-like tags or manual dispatch with `tag`, uses `flakehub-push`.
- Dependencies/integration: Nix/FlakeHub ecosystem only.
- Risks and study notes: Publishes output paths publicly; manual dispatch trusts provided tag ref.

## `sources/bpftrace/.github/workflows/issue-metrics.yml`
- Purpose: Generates monthly issue/PR metrics summaries on demand.
- Important symbols/configuration: Computes last month date range with shell, runs `github-community-projects/issue-metrics@v3` twice, appends to step summary.
- Dependencies/integration: GitHub token-backed search queries.
- Risks and study notes: Pure project-ops workflow; date math assumes GNU `date`.

## `sources/bpftrace/.github/workflows/release.yml`
- Purpose: Builds release assets and uploads them to a published GitHub release.
- Important symbols/configuration: `nix develop --command bash -c "OUT=./assets ./scripts/create-assets.sh"` then `gh release upload`.
- Dependencies/integration: Depends on release assets script and GitHub CLI availability.
- Risks and study notes: Upload step assumes `gh` auth through `GITHUB_TOKEN`.

## `sources/bpftrace/.github/workflows/static.yml`
- Purpose: Runs static build workflow on push and PR.
- Important symbols/configuration: Simple checkout + `./.github/include/static.sh`.
- Dependencies/integration: Delegates all logic to the helper script.
- Risks and study notes: Minimal workflow surface; failures likely come from Docker/static-link environment.

## `sources/bpftrace/.github/workflows/stdlib-docs.yml`
- Purpose: Ensures generated stdlib docs stay in sync with source `.bt` files/scripts.
- Important symbols/configuration: Trigger path filters, `./scripts/generate_stdlib_docs.py`, `git diff --exit-code docs/stdlib.md`.
- Dependencies/integration: Python setup only; no Nix.
- Risks and study notes: Fails if generated docs were not committed; message explicitly documents the remediation command.

## `sources/bpftrace/CMakeLists.txt`
- Purpose: Top-level build definition for bpftrace, dependency discovery, feature gating, and subdirectory wiring.
- Important symbols/configuration: Version triplet `0.26.0`, options like `STATIC_LINKING`, `ENABLE_SKB_OUTPUT`, `USE_SYSTEM_LIBBPF`, LLVM bounds (`18..22` except Debug), `BPFTRACE_FLAGS`, and subdirs `src/tests/tools/man`.
- Dependencies/integration: Centralizes all custom `Find*.cmake` modules, libbpf/libbcc/LLVM/Clang discovery, and compile flags.
- Risks and study notes: LLVM version policy changes with build type; vendored libbpf is preferred and system libbpf must be static; several features are opportunistic (`LIBDW`, `LIBPCAP`, `LIBBLAZESYM`, DW unwind).

## `sources/bpftrace/cmake/BuildBPF.cmake`
- Purpose: Custom CMake function for producing BPF-related intermediate artifacts: bitcode, GCC-built object with BTF, linked binary with DWARF, raw `.BTF`, and function lists.
- Important symbols/configuration: `bpf(NAME ...)` function, required tools (`gcc`, `bpftool`, `pahole`, `llvm-objcopy`, `clang`, `nm`, `awk`).
- Dependencies/integration: Used by the build to prepare embedded/test BPF assets with both LLVM and GCC/pahole paths.
- Risks and study notes: The comments explain the non-obvious split pipeline: LLVM for BPF bitcode, GCC+pahole for correct BTF/DWARF artifacts; custom targets avoid multi-consumer custom-command races.

## `sources/bpftrace/cmake/CmakeUninstall.cmake.in`
- Purpose: Generated uninstall script removing files listed in `install_manifest.txt`.
- Important symbols/configuration: Reads manifest, iterates files, removes them with `cmake -E remove`.
- Dependencies/integration: Wired by top-level `uninstall` target.
- Risks and study notes: Only removes files, not directories; aborts on the first failed removal.

## `sources/bpftrace/cmake/Embed.cmake`
- Purpose: CMake helper to embed source files as generated headers.
- Important symbols/configuration: `embed(NAME SOURCE ...)`, `xxd -i` generation, secondary generation through `EmbedRun.cmake` and `Embed.tmpl`.
- Dependencies/integration: Build-time asset embedding pipeline.
- Risks and study notes: Uses build-directory intermediates; any namespace/template assumptions live outside this snippet in `Embed.tmpl`.

## `sources/bpftrace/cmake/EmbedRun.cmake`
- Purpose: Build-phase script that reads generated hex data and runs `configure_file`.
- Important symbols/configuration: `file(READ ${SOURCE} DATA)` then `configure_file(${TEMPLATE} ${OUTPUT})`.
- Dependencies/integration: Invoked from `Embed.cmake` custom commands.
- Risks and study notes: Exists solely because `file()` runs at configure time unless isolated in a script.

## `sources/bpftrace/cmake/FindGMock.cmake`
- Purpose: Custom finder for Google Mock libraries and headers.
- Important symbols/configuration: `GMOCK_INCLUDE_DIRS`, `GMOCK_LIBRARIES`, `GMOCK_MAIN_LIBRARIES`, `GMOCK_MSVC_SEARCH`, helper functions `_gmock_find_library()` and `_gmock_append_debugs()`.
- Dependencies/integration: Test-only build support.
- Risks and study notes: Includes MSVC-specific library naming/layout logic; outputs debug/optimized tuples when debug libs exist.

## `sources/bpftrace/cmake/FindLibBcc.cmake`
- Purpose: Finds libbcc and related runtime/static pieces, with extra checks needed for static linking.
- Important symbols/configuration: `LIBBCC_LIBRARIES`, `LIBBCC_BPF_LIBRARIES`, `LIBBCC_LOADER_LIBRARY_STATIC`, `LIBBCC_BPF_CONTAINS_RUNTIME`.
- Dependencies/integration: Required top-level dependency; interacts with `LibBpf`, `LibElf`, `LibLzma`, optionally `LibZ`.
- Risks and study notes: Static linking path manually pulls transitives; runtime capability check uses `bcc_usdt_foreach` as a proxy, not because bpftrace uses it directly.

## `sources/bpftrace/cmake/FindLibBfd.cmake`
- Purpose: Finds libbfd/libopcodes and determines disassembler API details.
- Important symbols/configuration: `LIBBFD_STATIC`, `LIBIBERTY_LIBRARIES`, `LIBSFRAME_LIBRARIES`, and `LIBBFD_INIT_DISASM_INFO_FOUR_ARGS_SIGNATURE`.
- Dependencies/integration: Enables BFD-backed disassembly in the main build.
- Risks and study notes: Static libbfd requires many extra manual link dependencies; compile-check probes the `init_disassemble_info` signature.

## `sources/bpftrace/cmake/FindLibBlazesym.cmake`
- Purpose: Finds `blazesym_c`.
- Important symbols/configuration: `LIBBLAZESYM_INCLUDE_DIRS`, `LIBBLAZESYM_LIBRARIES`.
- Dependencies/integration: Optional symbolization feature gate.
- Risks and study notes: Simple presence check only; no version probing here.

## `sources/bpftrace/cmake/FindLibBpf.cmake`
- Purpose: Finds libbpf either as a system static library or builds/imports the vendored submodule.
- Important symbols/configuration: `USE_SYSTEM_LIBBPF`, vendored build outputs under `${CMAKE_CURRENT_BINARY_DIR}/libbpf`, parsed `LIBBPF_VERSION_MAJOR/MINOR`.
- Dependencies/integration: Core dependency for both runtime and embedded stdlib BPF code.
- Risks and study notes: System libbpf must be static by design; vendored headers are installed during configure time because generated embedded code depends on them early.

## `sources/bpftrace/cmake/FindLibBz2.cmake`
- Purpose: Finds static `libbz2.a`.
- Important symbols/configuration: `LIBBZ2_LIBRARIES`.
- Dependencies/integration: Likely used by static-linking dependency chains elsewhere.
- Risks and study notes: Static-only lookup means dynamic-only systems will fail this finder.

## `sources/bpftrace/cmake/FindLibCereal.cmake`
- Purpose: Finds cereal headers.
- Important symbols/configuration: `LIBCEREAL_INCLUDE_DIRS`.
- Dependencies/integration: Required header-only dependency for the main build.
- Risks and study notes: No versioning or feature checks.

## `sources/bpftrace/cmake/FindLibDw.cmake`
- Purpose: Finds `libdw`/`libdwfl`.
- Important symbols/configuration: `LIBDW_INCLUDE_DIRS`, `LIBDW_LIBRARIES`.
- Dependencies/integration: Enables optional DWARF-related features.
- Risks and study notes: Searches common `elfutils` suffixes; plain presence finder only.

## `sources/bpftrace/cmake/FindLibEbl.cmake`
- Purpose: Finds `libebl`.
- Important symbols/configuration: `LIBEBL_LIBRARIES`.
- Dependencies/integration: Likely part of static libdw/libbfd dependency trees.
- Risks and study notes: Static-library centric and minimal.

## `sources/bpftrace/cmake/FindLibElf.cmake`
- Purpose: Finds `libelf`.
- Important symbols/configuration: `LIBELF_INCLUDE_DIRS`, `LIBELF_LIBRARIES`.
- Dependencies/integration: Required dependency for libbpf and ELF processing.
- Risks and study notes: Straightforward finder, no ABI/version checks.

## `sources/bpftrace/cmake/FindLibLzma.cmake`
- Purpose: Finds static `liblzma.a`.
- Important symbols/configuration: `LIBLZMA_LIBRARIES`.
- Dependencies/integration: Used for static linkage chains.
- Risks and study notes: Static-only expectation again narrows compatible environments.

## `sources/bpftrace/cmake/FindLibOpcodes.cmake`
- Purpose: Finds GNU `libopcodes` and headers.
- Important symbols/configuration: `LIBOPCODES_INCLUDE_DIRS`, `LIBOPCODES_LIBRARIES`.
- Dependencies/integration: Paired with `LibBfd` for disassembly support.
- Risks and study notes: No API signature probing here; that happens in `FindLibBfd.cmake`.

## `sources/bpftrace/cmake/FindLibPcap.cmake`
- Purpose: Finds `libpcap`.
- Important symbols/configuration: `LIBPCAP_INCLUDE_DIRS`, `LIBPCAP_LIBRARIES`.
- Dependencies/integration: Optional, gated by `ENABLE_SKB_OUTPUT`.
- Risks and study notes: Uses broad standard path guesses plus env vars.

## `sources/bpftrace/cmake/FindLibZ.cmake`
- Purpose: Finds static `libz.a`.
- Important symbols/configuration: `LIBZ_LIBRARIES`.
- Dependencies/integration: Used for static linking of other libraries.
- Risks and study notes: Static-only lookup can fail on systems with only shared zlib dev packages.

## `sources/bpftrace/cmake/Util.cmake`
- Purpose: Utility to strip a transitive dependency from interface link libraries.
- Important symbols/configuration: `unlink_transitive_dependency(targets, dep_to_remove)`.
- Dependencies/integration: Build-graph cleanup helper.
- Risks and study notes: Operates only on existing targets and only `INTERFACE_LINK_LIBRARIES`; silent skip for missing targets.

## `sources/bpftrace/cmake/Version.cmake`
- Purpose: Generates an up-to-date version header and encodes minimum supported kernel version constants.
- Important symbols/configuration: `BPFTRACE_BASE_VERSION`, `BPFTRACE_VERSION`, git short hash probe, `MIN_KERNEL_VERSION_*`.
- Dependencies/integration: Included during configure to create `version.h`.
- Risks and study notes: Git hash is optional fallback; minimum kernel version is fixed here, so changing support policy requires updating this script.

## `sources/bpftrace/scripts/bpftrace_tidy.sh`
- Purpose: Builds bpftrace and runs `bpftrace --fmt` over all `.bt` files in `src`, `tests`, and `tools`.
- Important symbols/configuration: `BUILD_DIR=build-bpftrace-tidy`, `run()` wrapper via `nix develop`, `find ... -exec "$BUILD_DIR/src/bpftrace" --fmt`.
- Dependencies/integration: Used by the tidy workflow.
- Risks and study notes: Script rewrites files in place; despite a `FIX=` variable, there is no no-op/check-only mode.

## `sources/bpftrace/scripts/check_kernel_features.sh`
- Purpose: Checks a kernel config for required BPF/ftrace/kprobe/uprobes/debugfs options.
- Important symbols/configuration: `check_opt()` and the fixed list of `CONFIG_*` requirements.
- Dependencies/integration: Standalone diagnostic script.
- Risks and study notes: Uses `zgrep` against either plain config files or `/proc/config.gz`; only `=y` is accepted, not modules.

## `sources/bpftrace/scripts/clang_tidy.sh`
- Purpose: Configures/builds the project and runs `run-clang-tidy` against source/test C++ files.
- Important symbols/configuration: `BUILD_DIR=build-clang-tidy`, optional `-u` to set `FIX=-fix`, explicit regex excluding `libbpf` and limiting to `src|tests`.
- Dependencies/integration: Used by the clang-tidy workflow and depends on Nix-provided clang tooling.
- Risks and study notes: Builds the full project to generate headers/compile commands; file regex is intentionally explicit to avoid generated-parser noise.
