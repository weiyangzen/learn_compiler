## `sources/libbpf/src/libbpf.h`
- Purpose: primary public libbpf API surface for opening ELF BPF objects, preparing/loading them, attaching programs, manipulating maps/links, probing kernel support, and working with skeletons, ring/perf buffers, and the static linker.
- Important symbols/configuration: `libbpf_major_version()`, `libbpf_minor_version()`, `libbpf_version_string()` expose library version; `enum libbpf_errno` defines libbpf-private error space starting at 4000; most extensible option structs begin with `size_t sz` and end with a `...__last_field` macro for forward/backward compatibility checks; `bpf_object_open_opts` is especially important because it controls object naming, relaxed map parsing, pin root, custom kconfig/BTF, verifier/BTF log buffers, and BPF token creation.
- API organization: opaque handles are `bpf_object`, `bpf_program`, `bpf_map`, `bpf_link`, `ring_buffer`, `perf_buffer`, and skeleton structs. The header groups lifecycle APIs (`bpf_object__open*`, `prepare`, `load`, `close`), iterators/macros (`bpf_object__for_each_program`, `bpf_object__for_each_map`), attach helpers for many attach types, map metadata and CRUD helpers, XDP/TC helpers, feature probes, and skeleton/linker APIs.
- Dependencies/integration: depends directly on kernel UAPI types from `<linux/bpf.h>` and on local compatibility headers `libbpf_common.h` and `libbpf_legacy.h`. Many prototypes mirror kernel concepts closely, so ABI stability depends on consistent struct layout and option-struct size validation.
- Risks: this file is ABI-critical; renaming/removing exported functions or reordering public struct fields would break consumers. Many APIs are phase-sensitive (`set_*` before load, `attach_*` after load). Some helpers rely on exact buffer sizing, especially per-CPU map values and verifier log buffers. Automatic pinning/token behavior can also be surprising if env vars or default paths are active.
- Study notes: pay attention to the `sz`-based options pattern, the split between generic attach (`bpf_program__attach`) and explicit attach helpers, and the distinction between public stable names here versus compatibility aliases in `libbpf_legacy.h`.

## `sources/libbpf/src/libbpf.map`
- Purpose: GNU ld version script controlling which symbols are exported from shared libbpf and which symbol version each export belongs to.
- Important symbols/configuration: versions progress from `LIBBPF_0.0.1` through `LIBBPF_1.8.0`; each block adds new `global:` exports and inherits the previous version. `local: *;` in the first block hides everything else.
- ABI role: this is the shared-library ABI contract. It lets old binaries keep resolving older symbol versions while newer APIs are added without breaking compatibility. It also documents when public APIs first appeared.
- Dependencies/integration: must stay aligned with declarations in `libbpf.h`/`libbpf_legacy.h` and with implementation-side symbol-versioning helpers in `libbpf_internal.h` (`DEFAULT_VERSION`, `COMPAT_VERSION`).
- Risks: any mismatch between this map and actual exported implementation names will cause link/load failures. Removing or moving symbols across versions is ABI-breaking. Compatibility aliases like `bpf_program__get_type` vs `bpf_program__type` show that legacy names remain exported intentionally.
- Study notes: this file is the fastest way to identify public ABI growth over time and to separate genuinely public API from internal helpers.

## `sources/libbpf/src/libbpf_common.h`
- Purpose: shared public macros for symbol visibility, deprecation tagging, API version gating, overload shims, and safe initialization/reset of extensible option structs.
- Important symbols/configuration: `LIBBPF_API` defaults to `visibility("default")`; `LIBBPF_DEPRECATED_SINCE()` conditionally marks APIs deprecated based on `LIBBPF_MAJOR_VERSION`/`LIBBPF_MINOR_VERSION`; `___libbpf_overload` macros emulate argument-count overloading for compatibility; `LIBBPF_OPTS` and `LIBBPF_OPTS_RESET` zero-fill structs and set `.sz`.
- Dependencies/integration: includes `libbpf_version.h` and uses libc `memset`/`memcpy`. `LIBBPF_OPTS` is used throughout the C sources and in public examples to construct option structs that cooperate with `OPTS_VALID` checks from `libbpf_internal.h`.
- Risks: the compound-literal/padding-zeroing trick is practical but explicitly “not guaranteed”; it depends on compiler behavior enough that public structs still need runtime validation. The overload macros are preprocessor-heavy and easy to misuse if argument counts change.
- Study notes: this header explains the design pattern seen all over libbpf: extensible structs with `.sz` plus zeroed tail bytes for compatibility.

## `sources/libbpf/src/libbpf_internal.h`
- Purpose: internal-only utility header collecting portability hacks, symbol-versioning macros, logging/error helpers, option validation macros, BTF/ELF helpers, feature-probe definitions, fd utilities, and small inline algorithms used across libbpf internals.
- Important symbols/configuration: `#pragma GCC poison` blocks kernel-only typedefs and `reallocarray`; `DEFAULT_VERSION`/`COMPAT_VERSION` abstract shared-vs-static symbol export behavior; `struct bpf_link` defines common internal link state; `libbpf_reallocarray`, `libbpf_strlcpy`, `dup_good_fd`, `ensure_good_fd`, `reuse_fd` are foundational helpers; `OPTS_VALID`, `OPTS_HAS`, `OPTS_GET`, `OPTS_SET` implement public option-struct compatibility checks; `enum kern_feature_id` and `struct kern_feature_cache` define kernel capability caching.
- BTF/ELF role: defines `struct btf_ext`, field iterators, byte-swap helpers, `struct btf_map_def`, relocation/BTF load helpers, ELF symbol-resolution helpers, and CO-RE candidate APIs used by the linker and object loader.
- Dependencies/integration: pulls in `<libelf.h>`, `<linux/err.h>`, `<sys/syscall.h>`, `relo_core.h`, public `libbpf.h`, and `btf.h`. Many `.c` files in this subset depend on its macros for logging, error normalization, and option handling.
- Risks: this is dense infrastructure code with many ABI-adjacent assumptions: struct tail-zeroing, endian conversions, direct syscall use, and manual fd lifetime rules. `ensure_good_fd()` deliberately closes low fds after duping, so ownership assumptions matter. Feature caches and global helpers are easy places for subtle cross-platform behavior differences.
- Study notes: treat this as the internal contract layer. Understanding `libbpf_err*`, option validation macros, and BTF/ELF helper types makes the rest of the implementation much easier to read.

## `sources/libbpf/src/libbpf_legacy.h`
- Purpose: compatibility header preserving deprecated/discouraged APIs and pre-1.0 strict-mode concepts so older or 1.0-transitioned applications still compile and link.
- Important symbols/configuration: `enum libbpf_strict_mode` documents historical behavioral toggles such as clean pointer returns, direct error codes, strict SEC naming, no global object list, auto memlock rlimit bumping, and rejection of legacy `SEC("maps")`; `libbpf_set_strict_mode()` remains exported but comments say it has no effect as of 1.0; aliases like `bpf_program__get_type`, `bpf_map__get_pin_path`, `btf__get_raw_data` remain available.
- Dependencies/integration: includes `<linux/bpf.h>` and `libbpf_common.h`; `libbpf.h` includes this header so legacy names remain visible to users by default.
- Risks: callers may assume strict-mode flags still change behavior, but comments here explicitly say they do not. The header intentionally preserves non-ideal naming patterns, so new code should avoid depending on them.
- Study notes: useful for understanding why `libbpf.map` still exports older symbol names and how libbpf maintained source compatibility across the 1.0 transition.

## `sources/libbpf/src/libbpf_probes.c`
- Purpose: runtime feature probing helpers for kernel BPF program types, map types, helpers, raw BTF loading, and kernel version derivation used by probing.
- Important symbols/configuration: `get_ubuntu_kernel_version()` and `get_debian_kernel_version()` compensate for distro kernels where `uname().release` does not match the kernel version expected by BPF verifier checks; `probe_prog_load()` builds minimal programs and sets required `bpf_prog_load_opts` for special program types; `probe_map_create()` creates representative maps, with special handling for local storage maps, ringbuf/user_ringbuf, struct_ops, arena, and map-in-map cases; `libbpf_probe_bpf_*` APIs wrap these probes for public use.
- Dependencies/integration: relies on public `bpf.h` syscall wrappers (`bpf_prog_load`, `bpf_map_create`, `bpf_btf_load`) plus internal helpers/macros from `libbpf_internal.h`, especially `LIBBPF_OPTS`, BTF encoding macros, and `libbpf_err`.
- Risks: probes are heuristic and sometimes interpret specific verifier messages (`exp_msg`, helper-error substrings) to decide support. Kernel message wording changes could affect accuracy. Several probes require privileges and may consume lockable memory, matching the public warning in `libbpf.h`.
- Study notes: this file shows libbpf’s philosophy for “support detection”: attempt a minimally valid kernel operation, then classify success or a known expected failure as support.

## `sources/libbpf/src/libbpf_utils.c`
- Purpose: small utility implementations: public error-string conversion, internal errno-string formatting, and a local SHA-256 implementation.
- Important symbols/configuration: `libbpf_strerror()` maps either standard errno values or libbpf-private errors from `enum libbpf_errno` to human-readable messages; `libbpf_errstr()` returns short thread-local negative errno strings used in logging; `libbpf_sha256()` plus `sha256_blocks()` provide internal hashing with explicit endian helpers.
- Dependencies/integration: uses `libbpf_internal.h` for `libbpf_err`, `ror32`, and logging/error conventions. The SHA-256 routine is exposed internally via the declaration in `libbpf_internal.h`.
- Risks: `libbpf_strerror()` returns `-ERANGE` if buffers are too small; callers must supply storage. The error table only covers libbpf-private errno range explicitly listed. SHA-256 code is self-contained and performance-oriented but low-level; any arithmetic or padding mistake would affect downstream hashing users.
- Study notes: this file is mostly foundational plumbing. The thread-local buffer in `libbpf_errstr()` is important for safe logging across threads without heap allocation.

## `sources/libbpf/src/libbpf_version.h`
- Purpose: compile-time library version constants.
- Important symbols/configuration: `LIBBPF_MAJOR_VERSION 1` and `LIBBPF_MINOR_VERSION 8`.
- Dependencies/integration: consumed by `libbpf_common.h` for deprecation gating and presumably by public version-reporting APIs declared in `libbpf.h`.
- Risks: changing these values affects deprecation macro expansion at compile time, not just runtime reporting.
- Study notes: this header is the source of truth for the current API version in this subset.

## `sources/libbpf/src/linker.c`
- Purpose: implementation of libbpf’s static BPF linker, which merges multiple relocatable BPF ELF objects into a single relocatable ELF while reconciling ELF sections, symbols, relocations, BTF, and `.BTF.ext`.
- Important symbols/configuration: core state structs are `src_sec`, `src_obj`, `glob_sym`, `dst_sec`, and `bpf_linker`; public entry points are `bpf_linker__new`, `bpf_linker__new_fd`, `bpf_linker__add_file`, `bpf_linker__add_fd`, `bpf_linker__add_buf`, `bpf_linker__finalize`, and `bpf_linker__free`.
- ELF/BTF flow: `linker_load_obj_file()` parses and sanity-checks input ELF/BTF/BTF.ext; section data is merged by name via `linker_append_sec_data()`; global/local symbol tables are rebuilt and deduplicated by `linker_append_elf_sym()`; relocations are remapped in `linker_append_elf_relos()`; BTF types are appended/remapped in `linker_append_btf()`; final `.BTF` and `.BTF.ext` are synthesized in `finalize_btf()`/`finalize_btf_ext()`.
- Matching logic: global symbol merging is strict. Strong/weak ELF semantics are enforced, externs require BTF, BTF compatibility is checked recursively by `glob_sym_btf_matches()`, and `.maps` definitions get special structural comparison through `parse_btf_map_def()` and `map_defs_match()`.
- Dependencies/integration: depends heavily on `libelf`, `btf.h`, `libbpf_internal.h`, and `strset.h`. It reuses many internal helpers: option validation, realloc wrappers, endianness helpers, BTF field iteration, map-def parsing, and memfd helpers.
- Risks: this is one of the most correctness-sensitive files in the subset. It manually rebuilds ELF layout, does byte-order conversions for executable sections, rewrites relocation targets, and mutates BTF type graphs. Error handling often assumes strict invariants about section names, symbol forms, and BTF completeness; unusual compiler output can fail hard. Extern resolution depends on consistent BTF metadata across objects.
- Study notes: read it as a pipeline: load/sanity check -> merge raw sections -> merge symbols/relos -> merge BTF/BTF.ext -> dedup/finalize output. The interplay between ELF symbol resolution and BTF type reconciliation is the key concept.

## `sources/libbpf/src/netlink.c`
- Purpose: libbpf’s netlink-based implementation for XDP attach/query and TC qdisc/filter management.
- Important symbols/configuration: generic send/recv helpers (`libbpf_netlink_open`, `libbpf_netlink_send_recv`, `libbpf_netlink_recv`) handle socket setup, sequence/pid validation, multipart messages, and extended ACK parsing. Public APIs implemented here include `bpf_xdp_attach`, `bpf_xdp_detach`, `bpf_xdp_query`, `bpf_xdp_query_id`, `bpf_tc_hook_create`, `bpf_tc_hook_destroy`, `bpf_tc_attach`, `bpf_tc_detach`, and `bpf_tc_query`.
- XDP role: attachment uses `RTM_SETLINK` with nested `IFLA_XDP` attributes and optional replace semantics. Querying first dumps `RTM_GETLINK` state, then optionally resolves generic-netlink family `"netdev"` to fetch feature flags and zero-copy segment limits.
- TC role: qdisc helpers configure either built-in `clsact` ingress/egress or custom qdisc mode. Filter attach/query/detach use `RTM_NEWTFILTER`, `RTM_GETTFILTER`, and `RTM_DELTFILTER` with `TCA_BPF_*` attributes; `tc_add_fd_and_name()` queries program info to synthesize a display name.
- Dependencies/integration: built on `nlattr.h` helpers, public `bpf.h` syscall wrappers, and internal logging/error utilities. It depends on many Linux routing/genetlink UAPIs.
- Risks: netlink message construction is manual and buffer-bounded by `struct libbpf_nla_req::buf[128]`, so attribute growth can hit `-EMSGSIZE`. Query paths rely on exact kernel attribute layouts and family availability. TC APIs validate option combinations strictly; caller misuse is rejected early.
- Study notes: the internal pattern is reusable: build `libbpf_nla_req`, add nested attrs with `nlattr_*`, send, then parse with `libbpf_nla_parse` helpers.

## `sources/libbpf/src/nlattr.c`
- Purpose: parser/validator utilities for netlink attribute streams plus extended-ACK error message extraction.
- Important symbols/configuration: `nla_attr_minlen` maps attribute type to minimum payload size; `libbpf_nla_parse()` walks attributes, validates them against optional `libbpf_nla_policy`, and builds a type-indexed table; `libbpf_nla_parse_nested()` parses nested attrs; `libbpf_nla_dump_errormsg()` extracts `NLMSGERR_ATTR_MSG` from `NLM_F_ACK_TLVS`.
- Dependencies/integration: tightly coupled with `nlattr.h` iteration/data access helpers and with `netlink.c`, which uses these functions for route/genetlink parsing and kernel error reporting.
- Risks: duplicate attribute types are allowed but older ones are silently overwritten after a warning. Validation is intentionally minimal and policy-driven; callers must supply correct `maxtype` and policies.
- Study notes: this is a thin userspace netlink parsing layer, not a full generic framework. The extended ACK dump path is important for actionable kernel-side diagnostics.

## `sources/libbpf/src/nlattr.h`
- Purpose: declarations and inline helpers for constructing and parsing netlink attributes/messages in libbpf.
- Important symbols/configuration: defines libbpf-local attribute policy types (`LIBBPF_NLA_*`), `struct libbpf_nla_policy`, and compact request wrapper `struct libbpf_nla_req` with a fixed 128-byte attribute buffer. Inline helpers provide typed attribute reads, payload length calculation, attribute iteration, message tail calculation, attribute append, and nested-attribute begin/end.
- Dependencies/integration: includes Linux netlink/rtnetlink/genetlink UAPI headers and is used directly by `netlink.c` and `nlattr.c`.
- Risks: `nlattr_add()` is strict about buffer capacity and about `data`/`len` consistency. Because request storage is fixed-size, callers must keep message layouts small or handle `-EMSGSIZE`.
- Study notes: this header explains the message-building style in `netlink.c`; `nlattr_begin_nested()`/`nlattr_end_nested()` are the core primitives for composing nested kernel netlink attributes.
