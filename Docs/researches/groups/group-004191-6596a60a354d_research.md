## `sources/bpf-next/scripts/rustdoc_test_gen.rs`
- Purpose: converts saved `rustdoc` doctest fragments under `rust/test/doctests/kernel` into two generated test artifacts: Rust KUnit wrappers (`rust/doctests_kernel_generated.rs`) and a C KUnit suite registration file (`rust/doctests_kernel_generated_kunit.c`).
- Important symbols: `find_real_path()` reconstructs original `rust/kernel/.../*.rs` source paths from rustdoc’s underscore-flattened filenames; `main()` sorts doctest files, groups by source file, assigns stable per-file sequence IDs, computes `body_offset`, and emits overridden `assert!`/`assert_eq!` macros that route to `::kernel::kunit_assert*!`.
- Dependencies/integration: relies on `srctree`, the prior doctest builder naming convention (`{file}_{line}_{number}`), kernel Rust KUnit helpers, and KUnit C macros. Output path names show it is part of the kernel Rust doctest build pipeline.
- Risks/study notes: path reconstruction panics on zero or multiple candidates, so file/directory naming ambiguities under `rust/kernel` are fatal. Line mapping depends on finding literal `fn main() {` and on anchor arithmetic staying aligned with emitted wrapper lines.

## `sources/bpf-next/scripts/selinux/Makefile`
- Purpose: minimal build glue for SELinux helper scripts.
- Important symbols/configuration: `subdir-y := mdp` causes the `mdp` subdirectory to participate in the host-tools build.
- Dependencies/integration: depends on Kbuild’s `subdir-y` handling; it delegates actual compilation to `scripts/selinux/mdp/Makefile`.
- Risks/study notes: no local safeguards or conditionals; any issues are pushed into the subdir.

## `sources/bpf-next/scripts/selinux/install_policy.sh`
- Purpose: builds and installs a dummy SELinux policy tree into `/etc/selinux/dummy`, relabels filesystems, and sets the system to permissive dummy policy mode.
- Important symbols/configuration: hard root check via `id -u`; probes `setfiles`, `checkpolicy`, `selinuxenabled`; runs `mdp -m policy.conf file_contexts`; compiles `policy.$VERS`; rewrites `/etc/selinux/config`; writes `/.autorelabel`.
- Dependencies/integration: depends on `scripts/selinux/mdp/mdp`, `policycoreutils`, `checkpolicy`, `libselinux-utils`, and a system booted with SELinux disabled so relabeling can be done safely.
- Risks/study notes: destructive/admin-level script that overwrites SELinux config and relabel state, with backup only for existing `/etc/selinux/config`. Filesystem filter list is hardcoded and typo-sensitive; behavior is aimed at setup/testing, not safe incremental provisioning.

## `sources/bpf-next/scripts/selinux/mdp/Makefile`
- Purpose: builds the `mdp` host utility and declares generated cleanup targets.
- Important symbols/configuration: `hostprogs-always-y += mdp`; `HOST_EXTRACFLAGS` adds kernel and SELinux include paths from `srctree`/`objtree`; `clean-files := policy.* file_contexts`.
- Dependencies/integration: this is Kbuild host-tool plumbing for `mdp.c`, which consumes generated kernel SELinux headers such as `classmap.h`.
- Risks/study notes: include path correctness is essential because `mdp.c` pulls kernel-generated policy metadata headers directly.

## `sources/bpf-next/scripts/selinux/mdp/mdp.c`
- Purpose: generates a “dummy” SELinux policy and matching file contexts for a given kernel configuration, granting one base type broad self-access.
- Important symbols: `struct security_class_mapping`; included metadata headers `classmap.h`, `initial_sid_to_string.h`, `policycap_names.h`; macros `FS_USE` and `GENFSCON`; optional MLS mode via `-m`.
- Dependencies/integration: compiled as a host tool against kernel config headers (`linux/kconfig.h`) so emitted policy reflects enabled filesystem/security features. Used directly by `install_policy.sh`.
- Risks/study notes: output policy is intentionally permissive/minimal and not suitable as a real security policy. There is a visible typo risk in `FS_USE("xattr", "ocsfs2")`, and policy generation is compile-time-config dependent, so stale headers would skew output.

## `sources/bpf-next/scripts/sign-file.c`
- Purpose: signs kernel module files by appending a PKCS#7/CMS signature trailer plus `struct module_signature` metadata and marker bytes.
- Important symbols: `read_private_key_pkcs11()`, `read_private_key()`, `read_x509()`, `pem_pw_cb()`, `main()` option handling for `-s/-d/-p/-k`; trailer uses `MODULE_SIGNATURE_TYPE_PKCS7` and `MODULE_SIGNATURE_MARKER`.
- Dependencies/integration: tightly coupled to OpenSSL APIs and version split (`provider` path for 3.x, `ENGINE` fallback for older releases), `ssl-common.h` error helpers, and `<linux/module_signature.h>` ABI. Supports PKCS#11 URIs and `KBUILD_SIGN_PIN`.
- Risks/study notes: in-place signing actually writes to a temp sibling then renames, which is safer, but error handling exits hard on crypto failures. OpenSSL-version behavior changes matter, especially the ML-DSA/CMS_NOATTR workaround and provider/engine availability.

## `sources/bpf-next/scripts/sorttable.c`
- Purpose: mutates ELF kernel images in place to sort exception tables, and conditionally ORC unwind tables and `__mcount_loc` data, so runtime lookup code can assume sorted metadata.
- Important symbols: `do_file()` chooses machine-specific sort strategy; `do_sort()` locates ELF sections/symbols and clears `main_extable_sort_needed`; `sort_relative_table*()` normalize relative offsets before `qsort`; optional thread workers `sort_orctable()` and `sort_mcount_loc()`.
- Dependencies/integration: depends on `elf-parse.h`, ELF section/symbol layout, architecture `e_machine`, and compile-time feature flags `UNWINDER_ORC_ENABLED` / `MCOUNT_SORT_ENABLED`. Consumes optional `nm -S` symbol listings via `-s`.
- Risks/study notes: this is ABI-sensitive binary rewriting. Mistakes in relocation type assumptions, section discovery, or architecture handling corrupt `vmlinux`. Concurrency is limited to worker threads over shared globals, so thread setup and global initialization ordering matter.

## `sources/bpf-next/scripts/spdxcheck-test.sh`
- Purpose: smoke test wrapper for `scripts/spdxcheck.py`.
- Important symbols/configuration: checks both direct-file and stdin modes on `Makefile` and `Documentation/images/logo.gif`, then runs a full-tree scan with output discarded.
- Dependencies/integration: requires `python3` and `scripts/spdxcheck.py`; implicitly depends on being run from a repository root with those sample files present.
- Risks/study notes: very lightweight coverage; it validates basic invocation paths, not parser correctness across edge cases.

## `sources/bpf-next/scripts/spdxcheck.py`
- Purpose: validates SPDX identifiers/expressions in repository files and reports missing/invalid headers plus optional directory/file statistics.
- Important symbols: `read_spdxdata()` builds allowed license/exception sets from `LICENSES`; `id_parser` uses PLY lexer/parser to validate expressions including `AND/OR/WITH`; `parse_lines()` scans first `maxlines` lines for `SPDX-License-Identifier:`; exclusion handled by `pattern` and `read_exclude_file()`.
- Dependencies/integration: depends on `ply`, `gitpython` (`git.Repo`), repository `LICENSES/` contents, and optional `scripts/spdxexclude`. It traverses git trees rather than raw filesystem recursion for repo-wide checks.
- Risks/study notes: expression extraction is heuristic and line-oriented; malformed/multi-line comments or odd encodings may bypass or misparse. `t_ID()` contains a debug `print(tok)` on missing-parentheses path, suggesting leftover noisy behavior in an error case.

## `sources/bpf-next/scripts/ssl-common.h`
- Purpose: shared OpenSSL error-drain and fatal-check helpers for `sign-file` and related utilities.
- Important symbols: `drain_openssl_errors()` prints queued OpenSSL errors with call-site line number; `ERR(cond, fmt, ...)` drains errors then calls `errx(1, ...)` if the condition is true.
- Dependencies/integration: assumes OpenSSL error APIs and BSD-style `errx()` are available; included by tools that want consistent crypto error reporting.
- Risks/study notes: diagnostic text is hardcoded as `At main.c:%d`, which is misleading outside a file actually named `main.c`.

## `sources/bpf-next/scripts/syscall.tbl`
- Purpose: declarative syscall-number table for “more recently added architectures,” including ABI variants and compat/native entry points.
- Important symbols/configuration: columns are syscall number, ABI tag, public name, native implementation, optional compat implementation, with comments marking superseded APIs and reserved ranges.
- Dependencies/integration: consumed by the `syscallhdr.sh`, `syscallnr.sh`, and `syscalltbl.sh` generators to produce headers/tables.
- Risks/study notes: ordering and duplication are semantically important; mistakes propagate into generated syscall numbers and dispatch tables. Mixed ABI tags like `common`, `32`, `64`, `time32`, and architecture-specific tags are central to downstream filtering.

## `sources/bpf-next/scripts/syscallhdr.sh`
- Purpose: generates a UAPI-style header of `__NR_*` syscall number macros from a syscall table.
- Important symbols/configuration: options `--abis`, `--emit-nr`, `--offset`, `--prefix`; include guard derived from output filename; `grep` filters matching ABI rows and loop emits defines.
- Dependencies/integration: expects input lines in `syscall.tbl` format and standard shell tools (`grep`, `sed`, `basename`, `tr`). Used in build generation for arch syscall headers.
- Risks/study notes: ABI filtering is regex-based and unsorted; the last seen `nr` drives `__NR_*syscalls`, so input order must already be sane.

## `sources/bpf-next/scripts/syscallnr.sh`
- Purpose: generates a header containing only `__NR_<prefix>syscalls`, i.e. count/high-water-mark metadata.
- Important symbols/configuration: options `--abis` and `--prefix`; rows are filtered then numerically sorted before the max syscall number is computed.
- Dependencies/integration: simpler companion to `syscallhdr.sh`, still driven by `syscall.tbl` format and shell text tools.
- Risks/study notes: assumes the largest syscall number plus one is the right count; sparse numbering is tolerated but still influences reported total.

## `sources/bpf-next/scripts/syscalltbl.sh`
- Purpose: emits syscall dispatch macro invocations (`__SYSCALL`, `__SYSCALL_WITH_COMPAT`, etc.) from a syscall table, filling gaps with `sys_ni_syscall`.
- Important symbols/configuration: validates numeric ordering with `nxt`; recognizes compat `-` suppression and optional `noreturn` column; generates dense ranges by padding missing numbers.
- Dependencies/integration: downstream consumers provide definitions of `__SYSCALL*` macros. This is part of arch syscall table generation from `syscall.tbl`.
- Risks/study notes: duplicates or out-of-order numbers are fatal. Because it synthesizes gaps automatically, a missing intended row silently becomes `sys_ni_syscall`.

## `sources/bpf-next/scripts/tags.sh`
- Purpose: generates `tags`, `TAGS`, `gtags`, or `cscope` indexes over the kernel tree, with kernel-aware source discovery and regex augmentation.
- Important symbols/configuration: source collectors (`all_sources`, `all_compiled_sources`, `all_kconfigs`), mode handlers (`docscope`, `dogtags`, `xtags`), and large `regex_*` arrays for tagging macros that normal ctags would miss.
- Dependencies/integration: depends on environment like `SRCARCH`, `SUBARCH`, `srctree`, `ALLSOURCE_ARCHS`, and external tools (`ctags`/`etags`, `gtags`, `cscope`, `realpath`). It knows about generated `.cmd` files for compiled-source mode.
- Risks/study notes: behavior varies significantly by tool flavor and environment. Regex maintenance is high-risk because broken patterns silently degrade index quality rather than failing loudly.

## `sources/bpf-next/scripts/tools-support-relr.sh`
- Purpose: feature probe script for toolchain support of RELR packed relative relocations across compiler, linker, `nm`, and `objcopy`.
- Important symbols/configuration: compiles a tiny C object, tries linker flags `--pack-dyn-relocs=relr` then `-z pack-relative-relocs`, rejects GNU `nm` behavior if stderr is non-empty on RELR input.
- Dependencies/integration: requires `CC`, `LD`, `NM`, `OBJCOPY`; intended for configure-time/build-time capability detection.
- Risks/study notes: success criteria are behavioral rather than version-based, which is robust, but stderr heuristics are brittle if tool output wording changes.

## `sources/bpf-next/scripts/tracepoint-update.c`
- Purpose: validates that defined tracepoints are referenced by `__tracepoint_check`, warning about unused tracepoints in ELF objects/modules.
- Important symbols: section globals `check_data_sec` and `tracepoint_data_sec`; `for_each_shdr_str` iterates NUL-separated string sections; `make_trace_array()` builds a sorted lookup set; `process_tracepoints()` finds `__tracepoint_check` and `__tracepoints_strings`.
- Dependencies/integration: depends on `elf-parse.h` and ELF relocatable objects (`ET_REL`). Intended for build-time hygiene over `vmlinux` or modules (`--module` mode).
- Risks/study notes: global section pointers are reused across files, so correctness relies on per-file processing order and section discovery replacing them appropriately. It warns instead of failing for many module cases, so results are advisory.

## `sources/bpf-next/scripts/tracing/ftrace-bisect.sh`
- Purpose: assists manual binary search over ftrace filter candidates by splitting a full function list into test and non-test halves.
- Important symbols/configuration: takes `full-file`, `test-file`, `non-test-file`; counts lines, stops when one function remains, confirms before overwriting existing outputs, uses `sed` slices.
- Dependencies/integration: designed around `/sys/kernel/tracing/set_ftrace_filter` workflows described in comments, but the script itself only manipulates files.
- Risks/study notes: entirely manual-state driven; incorrect file moves between iterations will invalidate the bisect. Uses obsolete backticks and unquoted expansions, so paths with spaces are unsafe.

## `sources/bpf-next/scripts/unifdef.c`
- Purpose: full standalone implementation of `unifdef`, removing or preserving preprocessor-controlled regions based on known `-D/-U` symbol values.
- Important symbols: large state machines over `Linetype`, `Ifstate`, `Comment_state`, `Line_state`; `trans_table` drives directive handling; expression evaluator (`eval_unary`, `eval_table`, `ifeval`) supports `defined`, literals, and relational/logical ops.
- Dependencies/integration: self-contained C utility using stdio/err APIs; supports in-place overwrite via temp file and many compatibility flags (`-b`, `-B`, `-K`, `-k`, `-s`, `-S`, etc.).
- Risks/study notes: complexity is in parsing “dodgy” directives, comments, and partially evaluable expressions. It intentionally degrades ambiguous expressions to pass-through behavior in some modes; buffer limits (`MAXLINE`, `MAXDEPTH`, `MAXSYMS`) are explicit operational bounds.

## `sources/bpf-next/scripts/verify_builtin_ranges.awk`
- Purpose: cross-checks built-in module address range metadata against `System.map`, `modules.builtin`, and linker maps to verify symbol-to-module attribution.
- Important symbols: `get_module_info()` extracts module ownership from `.cmd` files and caches it; `addr2val()` trims high address bits to avoid overflow; multi-pass `ARGIND` logic loads ranges, annotates `System.map`, learns module names, then compares object/symbol provenance from `vmlinux.map` and optionally `vmlinux.o.map`.
- Dependencies/integration: requires gawk, linker map formats from GNU ld or LLVM lld, `.cmd` build artifacts, and the built-in module metadata files named in the usage comment.
- Risks/study notes: format-sensitive and stateful; small changes in linker map syntax or build artifacts can break matching. Failure messaging explicitly assumes out-of-tree `O=` builds are common and must be run from the object dir.

## `sources/bpf-next/scripts/xen-hypercalls.sh`
- Purpose: generates a deduplicated hypercall list by preprocessing Xen macro headers and extracting `__HYPERVISOR_*` defines.
- Important symbols/configuration: runs `$CPP $LINUXINCLUDE -dD -imacros` over each input header, then AWK maps numeric values to macro names so aliases collapse, finally emits `HYPERCALL(name)` lines.
- Dependencies/integration: depends on the C preprocessor environment and kernel include setup. Output is auto-generated text for downstream inclusion.
- Risks/study notes: uses `eval` on `$CPP`/`$LINUXINCLUDE`, so quoting and shell-safety depend on build environment discipline.

## `sources/bpf-next/scripts/xz_wrap.sh`
- Purpose: wrapper selecting architecture-tuned XZ compression parameters, especially BCJ filters and LZMA2 literal-position settings, for kernel image compression.
- Important symbols/configuration: `is_enabled()` reads `include/config/auto.conf`; architecture `case $SRCARCH` sets `ALIGN` and optional `BCJ`; `XZ_VERSION` gates new filters like `--arm64` and `--riscv`; final `exec` uses `--threads=1` and `dict=128MiB`.
- Dependencies/integration: depends on `XZ`, `SRCARCH`, config headers, and current XZ feature set. It aligns with decompressor expectations documented in comments.
- Risks/study notes: wrong arch/config detection hurts compression ratio or decompressor compatibility. Unknown arch falls back to guessed 2-byte alignment with only a warning.

## `sources/bpf-next/security/Kconfig`
- Purpose: top-level kernel security configuration menu defining core security toggles, LSM ordering, and inclusion of submodule Kconfigs.
- Important symbols/configuration: `SECURITY`, `SECURITYFS`, `SECURITY_NETWORK*`, `LSM_MMAP_MIN_ADDR`, `STATIC_USERMODEHELPER*`, `LSM`, and the legacy-major-LSM `choice`; also wires in many subtrees with `source`.
- Dependencies/integration: depends on broad kernel config symbols (`SYSFS`, `MULTIUSER`, `AUDIT`, `KUNIT`, architecture capability symbols). It is the integration hub for SELinux, AppArmor, Smack, TOMOYO, Landlock, IPE, integrity, and hardening configs.
- Risks/study notes: defaults encode policy decisions, especially the ordered `LSM` string and legacy conversion choice. Some options explicitly exclude known incompatible subsystems (`MSEAL_SYSTEM_MAPPINGS` vs `CHECKPOINT_RESTORE`).

## `sources/bpf-next/security/Makefile`
- Purpose: build manifest for the security subsystem.
- Important symbols/configuration: unconditional `commoncap.o`; conditional object/subdir inclusion keyed off `CONFIG_SECURITY`, `CONFIG_SECURITYFS`, specific LSM configs, `CONFIG_BPF_LSM`, `CONFIG_INTEGRITY`, etc.
- Dependencies/integration: Kbuild aggregation point connecting `security/` core objects with per-LSM subdirectories.
- Risks/study notes: ordering matters for some linked objects and implied init behavior, though finer LSM runtime order is configured elsewhere.

## `sources/bpf-next/security/apparmor/Kconfig`
- Purpose: declares AppArmor-specific configuration knobs, debug features, introspection/export options, and KUnit coverage.
- Important symbols/configuration: `SECURITY_APPARMOR` selects `AUDIT`, `SECURITY_PATH`, `SECURITYFS`, `SECURITY_NETWORK`; optional debug flags; policy introspection/export/hash toggles; `SECURITY_APPARMOR_KUNIT_TEST`.
- Dependencies/integration: hangs under top-level `SECURITY`; several options select crypto/compression helpers like `CRYPTO_LIB_SHA256`, `ZSTD_COMPRESS`, `ZSTD_DECOMPRESS`.
- Risks/study notes: comments call out memory/load-time tradeoffs for introspection and hashing. Some options are operationally important for checkpoint/restore and debugging, not just developer convenience.

## `sources/bpf-next/security/apparmor/Makefile`
- Purpose: builds the AppArmor LSM and generates several derived name tables used by the subsystem.
- Important symbols/configuration: `apparmor-y` object list; optional `crypto.o`; KUnit test object; generator commands `cmd_make-af`, `cmd_make-sock`, `cmd_make-caps`, `cmd_make-rlim`; generated headers `capability_names.h`, `rlim_names.h`, `net_names.h`.
- Dependencies/integration: consumes kernel UAPI headers and AppArmor Makefile recipes to synthesize lower-case string tables and mask macros for securityfs/introspection/policy handling.
- Risks/study notes: sed-based code generation is format-sensitive to upstream header layout. Generated rlimit mapping is architecture-sensitive and directly affects policy load semantics.

## `sources/bpf-next/security/apparmor/af_unix.c`
- Purpose: implements AppArmor fine-grained mediation for Unix-domain sockets, covering create/bind/listen/accept/socket options, peer communication, filesystem-backed sockets, and cached label propagation.
- Important symbols: match pipeline (`match_addr`, `match_to_local`, `match_to_sk`, `match_to_cmd`, `match_to_peer`, `match_label`); per-profile permission evaluators (`profile_*_perm`); public hooks like `aa_unix_create_perm`, `aa_unix_bind_perm`, `aa_unix_sock_perm`, `aa_unix_peer_perm`, `aa_unix_file_perm`; cache updaters `update_sk_ctx` / `update_peer_ctx`.
- Dependencies/integration: tightly coupled to AppArmor internal policy/DFA infrastructure (`aa_ruleset`, `aa_policydb`, `aa_do_perms`, audit structs, label APIs) and kernel Unix socket internals (`unix_sock`, `unix_peer`, socket paths, locking, RCU). Filesystem-backed sockets are delegated into file/path mediation via `unix_fs_perm()`.
- Risks/study notes: concurrency and cache coherence are central here: code mixes RCU, socket locks, reference counting, and per-socket cached labels. The distinction between FS sockets, abstract/anonymous addresses, and peer-label mediation is subtle; this file is a good entry point for understanding AppArmor’s newer AF_UNIX policy model.
