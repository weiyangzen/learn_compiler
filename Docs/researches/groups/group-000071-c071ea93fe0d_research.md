## `sources/bcc/scripts/build-deb.sh`
Builds Debian packages from the git checkout for `test`, `nightly`, or `release` flows. It initializes submodules, sources [`scripts/git-tag.sh`](sources/bcc/scripts/git-tag.sh) for `revision/release/git_subject`, archives `HEAD` plus the `src/cc/libbpf` submodule into a merged upstream tarball, then runs `debuild` with `DEB_BUILD_OPTIONS="nocheck parallel=${PARALLEL}"`. `test` mode rewrites `/usr/local/bin/dpkg-deb` via `sudo` to force low-compression packaging and updates changelog with `dch -b`; `nightly` updates changelog without `-b`. Integration-wise this is CI packaging glue for Jenkins/buildbot/GitHub Actions; main risks are privileged writes, dependence on git state/submodules, and fragile tar merging if archive layout changes.

## `sources/bcc/scripts/build-deb.sh.in`
Template variant for Debian packaging, likely used from a configured/exported source tree rather than a live git repo. It copies the current tree into a temp `bcc/` dir, makes `bcc_@REVISION_LAST@.orig.tar.gz`, and runs `debuild` with tests disabled and configurable parallelism. Dependencies are just `debuild` and the configured `@REVISION_LAST@` substitution. Study note: this is much simpler than `build-deb.sh` because it avoids git metadata and explicit submodule archiving, so it assumes the tree is already complete.

## `sources/bcc/scripts/build-release-rpm.sh`
Creates release RPMs in a temp rpmbuild root and also downloads pinned LLVM/Clang source tarballs (`llvmver=7.0.1`). It initializes submodules, merges main-tree and `libbpf` archives into `$git_tag_latest.tar.gz`, rewrites `SPECS/bcc+clang.spec` with computed `Version`/`Release`, then runs `rpmbuild -ba`. Dependencies include `rpmbuild`, `wget`, network access to `llvm.org`, and git tag metadata from [`git-tag.sh`](sources/bcc/scripts/git-tag.sh). Risk points are hard-pinned external URLs, no checksum verification for downloaded sources, and tight coupling to the spec template format.

## `sources/bcc/scripts/build-rpm.sh`
General RPM builder, similar to the release script but using `llvmver=3.7.1` and a different spec (`SPECS/bcc.spec`). It conditionally installs Python cachetools packages based on `VERSION_ID`, archives the repo plus `libbpf`, patches `Version`/`Release`, and runs `rpmbuild $RPM_WITH_OPTS`. Integration role is CI/test packaging for RPM distros. Risks are distro-version assumptions (`os-release` in cwd, numeric compare on `VERSION_ID`), `sudo dnf install` side effects, and dependence on spec placeholders matching the `sed` expressions.

## `sources/bcc/scripts/build_bpf_demo.sh`
Provisioning script for a libvirt/KVM VM used to build/demo BPF. It parses CLI options with `getopt`, renders a kickstart file through inline Ruby/ERB using variables like `PASSWORD`, `NAME`, `MIRROR`, and `GITHUB_ACCESS_TOKEN`, then calls `virt-install` with bridge/network/disk/serial-console options. Dependencies are `virt-install`, `virsh`, Ruby, libvirt paths, and a kickstart template. Risks are interactive cleanup on `EXIT`, privileged VM/image deletion, plaintext secret injection into rendered kickstarts, and old Fedora mirror defaults.

## `sources/bcc/scripts/c-style-check.sh`
Style gate for changed C/C++ files. It prepends `scripts/` to `PATH` so `git clang-format` can be found there, checks for `clang-format`, then runs `git clang-format $GITREF --diff --extensions h,c,cc` against `origin/master` by default and fails if any diff lines are produced. Integration role is lightweight pre-submit/CI formatting enforcement. Risk: only checks changed files relative to a ref, so formatting drift outside that diff is ignored.

## `sources/bcc/scripts/check-helpers.sh`
Consistency checker across multiple helper-definition sources. It extracts helper names from `src/cc/libbpf.c`, `docs/kernel-versions.md`, `src/cc/compat/linux/bpf.h`, `virtual_bpf.h`, and `src/cc/export/helpers.h`, diffs the sorted sets, and increments `ret` on mismatch. Dependencies are GNU `grep -P`, `diff`, and the exact textual formats of those files. Integration-wise it guards ABI/documentation sync for BPF helper declarations; risk is regex brittleness and false negatives/positives if file formats evolve.

## `sources/bcc/scripts/docker/auth.sh`
Authenticates Docker to `quay.io` for CI publishing. It derives the Quay username from `ORGNAME/REPONAME` plus `QUAY_BOT_NAME` defaulting to `bcc_buildbot`, and logs in with `docker login --password-stdin` using `QUAY_TOKEN`. Purpose is isolated registry auth for GitHub Actions/forks. Main risk is that missing `QUAY_TOKEN` exits success (`0`), so downstream jobs must not assume auth happened.

## `sources/bcc/scripts/docker/build.sh`
Docker wrapper that builds a distro-specific image and extracts package artifacts. It expects `DOCKER_REPO DOCKER_TAG OS_TAG [DISTRO]`, builds `docker/Dockerfile.${distro}` with `OS_TAG` as a build arg, then runs the image to copy `/root/bcc/*` into local `output/`. Dependencies are Docker and repo-local Dockerfiles. Integration role is package build encapsulation; risks are broad artifact copy semantics and no validation that `/root/bcc` contains only intended outputs.

## `sources/bcc/scripts/docker/push.sh`
Coordinates build-and-push tagging logic for Docker images. It builds an image tagged by `${git_sha}-${type_tag}`, pushes it, adds a `${refname}-${type_tag}` tag, and for default release targets may also push unsuffixed branch/tag refs plus `latest`, `edge`, and raw SHA tags on `master`. It depends on [`build.sh`](sources/bcc/scripts/docker/build.sh), registry auth, and GitHub Actions-style `github.ref`/`github.sha` inputs. Risks: undeclared `edge` environment usage, aggressive tag mutation, and branch/tag naming assumptions flowing directly into registry tags.

## `sources/bcc/scripts/git-tag.sh`
Small shared metadata script that derives packaging version fields from git. It computes `git_tag_latest`, `git_rev_count`, latest commit subject, `release`, and `revision=${git_tag_latest:1}` (dropping a leading `v`). This is central to `.deb`/`.rpm` version rewriting. Risk: assumes tags exist and are `v`-prefixed; repos or shallow clones without such tags will break version generation.

## `sources/bcc/scripts/py-style-check.sh`
Python style/lint gate for `tools/` and executable Python scripts. It runs `pycodestyle` recursively over `tools` with a fixed ignore list, then checks executable `*.py` files under `tools` and `examples` for a `#!/usr/bin/python` shebang. Integration role is CI hygiene. Risks: `find | xargs` is whitespace-sensitive, style failures only print an error message from the `|| echo` branch unless `set -e` catches the command chain behavior as intended, and the shebang policy is legacy-specific.

## `sources/bcc/snap/snapcraft.yaml`
Snap packaging manifest for `bcc` under `core18` with `strict` confinement and tracing-related plugs. The `bcc` part builds via CMake, rewrites Python shebangs to `env python3`, and synthesizes the snap version from latest git tag, commit count, date, and commit SHA; `stage` brings runtime Python/libs, and `wrapper` dumps launcher assets from `snap/local`. The massive `apps:` section exposes many BCC tools through a common `bcc-wrapper`, defining the snap’s CLI surface. Risks are pinned old toolchain/runtime packages (`llvm-4.0`, Python 3.6 paths, `core18`), huge maintenance burden in the app list, and tight dependence on wrapper behavior not shown here.

## `sources/bcc/src/CMakeLists.txt`
Top-level source subtree build switchboard. It toggles RTTI via `ENABLE_RTTI`, exports current source/binary dirs as include roots, skips `cc` when `PYTHON_ONLY` is set, and only adds `python`/`lua` when `ENABLE_CLANG_JIT` is enabled. Integration role is coarse feature gating for native vs language bindings. Study note: the tree is explicitly organized around the Clang JIT path; `python`/`lua` are not unconditional bindings.

## `sources/bcc/src/cc/CMakeLists.txt`
Core native build definition for libbcc/libbcc_bpf and related static/shared targets. It wires include paths for LLVM, libelf, optional `liblzma`/`libdebuginfod`, handles bundled vs packaged libbpf, generates `libbcc.pc` and `bcc_version.h`, chooses sources by LLVM version and `ENABLE_LLVM_NATIVECODEGEN`, then assembles `bcc-shared`, `bcc-static`, `bpf-shared`, `bpf-static`, optional API and USDT objects, and installation rules. Dependencies span LLVM/Clang libs, libelf, optional libbpf packaging, and frontends/usdt/api subdirs. Main risks are heavy conditional complexity, linker-flag sensitivity, and subtle ABI differences between external libbpf, extracted static objects, and vendored sources.

## `sources/bcc/src/cc/api/BPF.cc`
Main C++ high-level API implementation for compiling programs, attaching probes, managing perf buffers/events, symbol resolution, and USDT lifecycle. Key symbols are `BPF`, `USDT`, `StatusTuple`, helper functions like `uprobe_ref_ctr_supported`, `sanitize_str`, and event-name generation (`get_kprobe_event`, `get_uprobe_event`); it depends on `BPFModule`, low-level libbpf/bcc attach helpers, ELF/symbol helpers, `TableStorage`, and USDT internals. Integration role is the public ergonomic wrapper over libbcc internals for C++ users. Notable risks: `detach_all_uprobes_for_binary()` erases from `uprobes_` while range-iterating the same map, which is invalid; `detach_tracepoint_event()` intentionally does not detach kernel state because underlying helper is a stub; event-name shortening relies on `std::hash<std::string>`, which is implementation-defined and not a stable ABI identifier.

## `sources/bcc/src/cc/api/BPF.h`
Public header for the C++ API surface. It declares `USDT`, `BPF`, `open_probe_t`, many typed table accessors, probe/perf attach/detach methods, and helper validators for probe event naming. Dependencies are `BPFTable.h`, `bpf_module.h`, kernel `linux/bpf.h`, libbpf wrappers, and symbol APIs. Study notes: constructor ownership is centered on an internal `std::unique_ptr<BPFModule>`; table access is late-bound through `TableStorage`; and the API encodes BCC-specific behavior like uprobe-name sanitization and lazy build-symbol-cache creation.

## `sources/bcc/src/cc/api/BPFTable.cc`
Implements runtime table wrappers for generic maps, stack traces, perf buffers, perf event arrays, program arrays, cgroup arrays, devmaps, xskmaps, sockmaps, and sockhashes. Core dependencies are `TableDesc`, raw bpf syscalls via `libbpf.h`, CPU enumeration helpers, `perf_reader`, and symbolization helpers (`bcc_symcache_*`, `bcc_buildsymcache_*`). Integration role is translating generic map metadata into typed C++ operations with error-rich `StatusTuple` returns. Risks: several clear/remove paths are explicitly non-atomic, stack-symbol resolution caches require explicit lifetime management, and epoll/perf-buffer open/close order is delicate under partial failure.

## `sources/bcc/src/cc/api/BPFTable.h`
Template-heavy public declarations for typed BPF map access. `BPFTableBase` and `BPFQueueStackTableBase` centralize raw map syscalls; derived templates cover arrays, per-CPU arrays/hashes, map-in-map, storage maps, queue/stack, plus concrete wrappers for perf buffers/events and special tables. Dependencies are `TableDesc`, libbpf syscall wrappers, kernel `linux/bpf.h`, and `StatusTuple`. Study note: this is where type constraints are enforced at runtime (`desc.type` checks) and where per-CPU leaf alignment requirements are documented and validated.

## `sources/bcc/src/cc/api/CMakeLists.txt`
Minimal build file for the C++ API layer. It compiles `BPF.cc` and `BPFTable.cc` into both `api-static` and `api-objects`, and installs `BPF.h`/`BPFTable.h` as the libbcc public headers. Integration role is to make the API optionally embeddable into the larger static/shared lib composition defined one directory up.

## `sources/bcc/src/cc/bcc_btf.cc`
Implements BTF and `.BTF.ext` parsing/loading, including a vendored parser for extended BTF metadata and BCC-specific fixups. Major pieces are the `btf_ext_vendored` helpers that validate/relocate func/line/core-relo records, `BTFStringTable`, and `ebpf::BTF`, which sanitizes unsupported BTF kinds, injects missing source lines for remapped files, loads BTF into the kernel, and exposes map type-ID lookup. Dependencies are libbpf BTF APIs, Linux BTF structs, byte swapping, and `sec_map_def`. Risks include manual binary-section mutation, assumptions about LLVM-generated `.BTF` layout, and failure handling via error-pointer conventions mirrored from libbpf.

## `sources/bcc/src/cc/bcc_btf.h`
Declarations for the BTF support layer. It defines the vendored `.BTF.ext` structs/APIs and the `ebpf::BTF`/`BTFStringTable` classes used to load adjusted BTF into the kernel and query function/line info or map key/value type IDs. Integration role is to decouple the rest of BCC from libbpf version drift in extended-BTF handling. Study note: `sections_` is stored by reference in `BTF`, signaling tight coupling with loader-produced section metadata.

## `sources/bcc/src/cc/bcc_common.cc`
C ABI shim over `ebpf::BPFModule`. It exports creation/destruction, function/table metadata accessors, key/leaf formatters/parsers, perf event field introspection, and `bcc_func_load`, turning the C++ module object into an opaque `void *` handle for other language bindings or C consumers. Dependencies are entirely on `BPFModule` and C-compatible wrappers. Integration role is ABI stabilization: public C entrypoints live here even when implementation is C++.

## `sources/bcc/src/cc/bcc_common.h`
Header for the C ABI exported by `bcc_common.cc`. It declares opaque-module lifecycle, function/table inspection APIs, formatting/parsing helpers, perf-event field enumeration, and `bcc_func_load`. Study note: this is part of the externally consumable libbcc surface, so changes here are ABI-sensitive.

## `sources/bcc/src/cc/bcc_debug.cc`
LLVM/DWARF-based source-annotated disassembler for compiled BPF programs. `SourceDebugger::dump()` builds target MC infrastructure, reconstructs debug sections from `sections_`, opens DWARF line tables, disassembles each function from `ProgFuncInfo`, and emits annotated source/disassembly strings into `src_dbg_fmap_`; `adjustInstSize()` contains a workaround for `ld_pseudo`. Dependencies are deep LLVM MC/DWARF APIs and loader-produced section/function metadata. Risks are high LLVM-version sensitivity, many compile-time `#if LLVM_VERSION_MAJOR` branches, and assumptions about single compile unit / line table availability.

## `sources/bcc/src/cc/bcc_debug.h`
Declaration for `SourceDebugger`. It captures references to the LLVM module, section map, program-function metadata, original module source, and output map of disassembly strings. Integration role is narrow: a debug/inspection helper used by the Clang frontend/loader path. Study note: nearly all state is borrowed by reference, so caller lifetime guarantees matter.

## `sources/bcc/src/cc/bcc_elf.c`
Large ELF utility layer covering USDT note discovery, symbol iteration, separate debuginfo lookup, mini-debug-info decompression, debuginfod support, ELF type inspection, vDSO symbol extraction, build-id access, and text-memory reclamation via `madvise`. Key abstractions are `bcc_elf_file` for uniform ownership over fd/memory/archive-backed ELF objects and the debug-file search cascade (`symfs`, build-id, debuglink, mini debug info, debuginfod). Dependencies include `libelf`, optional `liblzma` and `debuginfod`, BCC zip/proc/symbol helpers, and low-level `/proc` access. Risks are extensive platform/ABI branching, manual memory/resource ownership, and security-sensitive handling of external debug artifacts and temporary vDSO files.

## `sources/bcc/src/cc/bcc_elf.h`
Public C header for ELF helpers. It exposes USDT enumeration, load-section iteration, eager/lazy symbol iteration, vDSO symbol iteration, ELF classification helpers, build-id lookup, symbol-string lookup, and `bcc_free_memory()`. Integration role is as the low-level binary-introspection API consumed by symbolization, USDT support, and potentially external callers.

## `sources/bcc/src/cc/bcc_exception.h`
Defines `StatusTuple`, BCC’s lightweight status/error carrier, plus `TRY2` and typed constructors under `ebpf::error`. It supports legacy integer error codes and newer enum-based codes (`OK`, `UNKNOWN`, `INVALID_ARGUMENT`, `PERMISSION_DENIED`, `SYSTEM`). Integration role is broad: most C++ APIs in this subset return `StatusTuple`. Study note: mixed int/enum code paths preserve backward compatibility but make semantic consistency dependent on caller discipline.

## `sources/bcc/src/cc/bcc_libbpf_inc.h`
Single include switch for external vs vendored libbpf headers. If `HAVE_EXTERNAL_LIBBPF` is defined it includes `<bpf/...>` headers; otherwise it includes the bundled `libbpf/src/...` copies. Integration role is compile-time indirection that lets the same sources target either packaged or submodule libbpf. Risk is header/API skew between supported external libbpf versions and the vendored snapshot.

## `sources/bcc/src/cc/bcc_perf_map.c`
Utilities for JVM/perf-map style symbol files. It detects `.map` files, derives namespace-aware `/tmp/perf-<nstgid>.map` paths via `/proc/<pid>/root`, reads `Tgid`/`NStgid`, and iterates symbol lines as `begin len name`. Dependencies are `/proc`, file readability, and the perf-map line format. Integration role is fallback symbol resolution for managed runtimes or JITs when ELF symbols are insufficient.

## `sources/bcc/src/cc/bcc_perf_map.h`
Header for perf-map helpers. It declares path/type checks, namespace TGID lookup, map-path synthesis, and symbol iteration callback types. Study note: this is intentionally tiny and C-friendly, reflecting its use as a low-level fallback utility.

## `sources/bcc/src/cc/bcc_proc.c`
Process and system introspection utilities. It resolves executables and shared objects (`which`, `which_so`), iterates executable modules from `/proc/<pid>/maps` with special handling for memfd and zip/apk mappings, enumerates kernel symbols from `/proc/kallsyms`, parses `ld.so.cache`, and heuristically guesses a process language from its executable/maps. Dependencies are substantial: `/proc`, `bcc_elf`, `bcc_perf_map`, `bcc_zip`, ELF/shared-library conventions, and architecture-specific address-space rules. Risks include brittle text parsing of procfs/cache formats, heuristic language detection, and path-length/namespace edge cases.

## `sources/bcc/src/cc/bcc_proc.h`
Public declarations for process/module/kernel-symbol helpers used by symbolization and probe attachment logic. It defines `mod_info`, module/kernel-symbol callback types, shared-library/executable lookup APIs, module iteration, kernel-symbol iteration, and process-language detection. Integration role is the C-facing contract for the process-introspection logic in `bcc_proc.c`.
