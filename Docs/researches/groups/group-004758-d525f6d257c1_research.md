## `sources/libbpf/src/relo_core.c`
Purpose: implements libbpf CO-RE relocation parsing, target matching, relocation value calculation, and instruction patching for field-, type-, and enum-value-based relocations against BTF.

- Important symbols: `bpf_core_parse_spec()` parses accessor strings into `bpf_core_spec`; `__bpf_core_types_are_compat()` and `__bpf_core_types_match()` define compatibility/matching rules; `bpf_core_spec_match()` resolves a local spec against a target type; `bpf_core_calc_relo_insn()` drives candidate evaluation and ambiguity detection; `bpf_core_patch_insn()` rewrites BPF instructions or poisons them; `bpf_core_format_spec()` renders debug strings.
- Key logic/configuration: handles flexible arrays via `is_flex_arr()`, strips typedef/modifier layers with `skip_mods_and_typedefs()`, distinguishes relocation classes with `core_relo_is_*()`, and treats `BPF_CORE_TYPE_ID_LOCAL` specially without candidate search. Field relocation can adjust memory access width when safe for pointers or unsigned ints.
- Dependencies: BTF helpers (`btf_type_by_id`, `btf_array`, `btf_members`, `btf_resolve_size`, etc.), BPF instruction encoding macros, libbpf/kernel logging macros, and data structures from `relo_core.h`.
- Integration role: this is the core ABI-relevant relocation engine used when adapting compiled BPF bytecode to target kernel type layouts at load time.
- Risks: recursion depth limits can reject deeply nested types; ambiguous multi-candidate matches hard-fail; bitfield handling is intentionally conservative and may poison instructions; field mem-size rewriting is only safe for narrow cases; anonymous-type support is restricted.
- Study notes: the file is organized as a pipeline: parse local spec -> match target candidates -> calculate original/new relocation values -> patch or poison instructions. The large comments around spec parsing and candidate search are the best guide to intended semantics.

## `sources/libbpf/src/relo_core.h`
Purpose: declares the public/internal data structures and APIs for CO-RE relocation handling shared by libbpf components.

- Important symbols: `struct bpf_core_accessor`, `struct bpf_core_spec`, `struct bpf_core_relo_res`, `struct bpf_core_cand`, `struct bpf_core_cand_list`; `BPF_CORE_SPEC_MAX_LEN` caps accessor depth at 64.
- Key API surface: type compatibility/match helpers, `bpf_core_calc_relo_insn()`, `bpf_core_patch_insn()`, `bpf_core_parse_spec()`, and `bpf_core_format_spec()`.
- Dependencies: Linux BPF UAPI types and opaque `struct btf` references.
- Integration role: contracts the relocation engine state between parsing, candidate discovery, relocation computation, and instruction rewriting.
- Risks: structure layout is effectively part of libbpf’s internal ABI; `BPF_CORE_SPEC_MAX_LEN` is a hard limit that callers must respect; comments indicate `orig_sz/new_sz` are meaningful only for direct memory-access relocation forms.
- Study notes: `bpf_core_spec` stores both raw low-level access path and high-level semantic accessors, which explains why matching and formatting can operate at different levels.

## `sources/libbpf/src/ringbuf.c`
Purpose: provides user-space consumers for kernel `BPF_MAP_TYPE_RINGBUF` and producers for `BPF_MAP_TYPE_USER_RINGBUF`, including mmap setup, epoll integration, record iteration, and blocking reserve semantics.

- Important symbols: `struct ring`, `struct ring_buffer`, `struct user_ring_buffer`; `ring_buffer__new/add/free/poll/consume`; `user_ring_buffer__new/reserve/reserve_blocking/submit/discard`.
- Key logic/configuration: ring mappings use one consumer page plus a duplicated data region (`page_size + 2 * max_entries`) so wrapped samples are readable linearly; `roundup_len()` strips busy/discard bits and aligns records; memory ordering relies on `smp_load_acquire()`/`smp_store_release()` and `__atomic_exchange_n`.
- Dependencies: `bpf_map_get_info_by_fd`, `mmap`, `epoll`, kernel ringbuf layout constants (`BPF_RINGBUF_HDR_SZ`, `BPF_RINGBUF_BUSY_BIT`, `BPF_RINGBUF_DISCARD_BIT`), and libbpf error helpers.
- Integration role: exposes the runtime data path between BPF programs and user space for both read-mostly ringbuf consumption and user-driven submissions to user ring buffers.
- Risks: assumes `max_entries` is power-of-two compatible with mask usage; callback errors short-circuit consumption; incorrect timeout handling or stale `errno` can affect blocking reserve behavior; mmap size truncation is explicitly guarded but only for `size_t` overflow.
- Study notes: consumer and producer variants mirror each other but swap writable/read-only mappings and event direction (`EPOLLIN` for kernel ringbufs, `EPOLLOUT` for user ringbufs).

## `sources/libbpf/src/skel_internal.h`
Purpose: shared support header for generated loader skeletons (`*.lskel.h`), abstracting kernel vs user-space allocation, map data staging, and minimal BPF syscalls used by loader programs.

- Important symbols: `struct bpf_map_desc`, `struct bpf_prog_desc`, `struct bpf_loader_ctx`, `struct bpf_load_and_run_opts`; helpers like `skel_map_create()`, `skel_map_update_elem()`, `skel_link_create()`, `bpf_load_and_run()`.
- Key logic/configuration: dual-mode implementation under `__KERNEL__`; `skel_prep_map_data()`/`skel_finalize_map_data()` differ significantly between kernel and user space; `BPF_SKEL_KERNEL` flag tells loader programs whether to use kernel or user memory access paths.
- Dependencies: BPF syscall ABI via `union bpf_attr`, platform syscall number `__NR_bpf`, mmap/syscall in user space, internal kernel BPF/map APIs in kernel mode.
- Integration role: this is the bootstrap layer used by generated skeleton loaders to create a temporary array map, load a syscall-type loader program, run it via `BPF_PROG_RUN`, and materialize final objects/maps.
- Risks: comments explicitly warn layouts are feature/version dependent; `MAP_FIXED` remap in `skel_finalize_map_data()` is delicate; `skel_closenz()` ignores fd `0`; `strncpy(attr.map_name, ...)` can silently truncate map names.
- Study notes: `bpf_load_and_run()` is the central sequence worth tracing end-to-end: create loader map -> populate/freeze/info -> load loader program -> test-run it with `bpf_loader_ctx`.

## `sources/libbpf/src/strset.c`
Purpose: implements a deduplicating string table backed by a contiguous byte buffer plus hashmap lookups keyed by offsets into that buffer.

- Important symbols: `struct strset`; `strset__new()`, `strset__free()`, `strset__find_str()`, `strset__add_str()`; internal `strset_hash_fn()`/`strset_equal_fn()` hash strings by dereferencing stored offsets.
- Key logic/configuration: strings live in `strs_data`; the hashmap key/value is the byte offset of each unique string; both lookup and insert append candidate bytes first so a transient offset can be hashed/compared before committing `strs_data_len`.
- Dependencies: `hashmap.h`, `libbpf_add_mem()`, `str_hash()`, standard string/memory routines.
- Integration role: likely supports compact string-section construction or deduplicated metadata assembly elsewhere in libbpf.
- Risks: correctness depends on the append-without-commit trick; malformed `init_data` lacking proper NUL termination boundaries would break the initialization walk; offsets are returned as signed `int`, so very large tables may be awkward despite `size_t` backing storage.
- Study notes: `strset__find_str()` intentionally mutates spare buffer capacity for probing but does not advance logical length, which is unusual but efficient.

## `sources/libbpf/src/strset.h`
Purpose: declares the opaque `strset` type and minimal API for constructing, querying, and exporting a deduplicated string buffer.

- Important symbols: `strset__new/free`, `strset__data`, `strset__data_size`, `strset__find_str`, `strset__add_str`.
- Dependencies: only standard `bool`/`size_t` headers at the interface level.
- Integration role: exposes string-table behavior without leaking storage or hashmap details.
- Risks: API returns integer offsets rather than pointers, so callers must treat results as indices into `strset__data()`; ownership/lifetime remains with the set.
- Study notes: header is intentionally narrow; all interesting semantics are in `strset.c`.

## `sources/libbpf/src/usdt.bpf.h`
Purpose: BPF-side runtime support for libbpf USDT attachments, including map definitions, per-argument decoding metadata, and helper APIs/macros for reading USDT probe arguments inside BPF programs.

- Important symbols: `struct __bpf_usdt_arg_spec`, `struct __bpf_usdt_spec`, maps `__bpf_usdt_specs` and `__bpf_usdt_ip_to_spec_id`, helpers `bpf_usdt_arg_cnt()`, `bpf_usdt_arg_size()`, `bpf_usdt_arg()`, `bpf_usdt_cookie()`, and the `BPF_USDT(...)` wrapper macro.
- Key logic/configuration: default capacities are controlled by `BPF_USDT_MAX_SPEC_CNT` and `BPF_USDT_MAX_IP_CNT`; `LINUX_HAS_BPF_COOKIE` decides whether spec lookup uses attach cookies or IP-to-spec map; bitfield-like packed metadata is explicitly versioned for compatibility, with `ARG_SIB` requiring newer libbpf.
- Dependencies: BPF helper headers, `struct pt_regs` access macros, BPF maps, probe-read helpers, and `__kconfig` support.
- Integration role: pairs with `usdt.c`; user space populates maps/spec IDs, and BPF-side helpers decode arguments at runtime from registers or user memory.
- Risks: comments mark this API as unstable/internal; map sizing must cover total distinct specs/attach points; endian-sensitive bitfield layout and big-endian fixups matter for portability.
- Study notes: `bpf_usdt_arg()` is the main execution path and cleanly shows the four supported argument location modes: constant, register, register dereference, and SIB.

## `sources/libbpf/src/usdt.c`
Purpose: user-space half of libbpf USDT support, covering ELF note discovery, USDT argument-spec parsing, target address resolution, spec-ID allocation/deduplication, and uprobe attachment.

- Important symbols: `struct usdt_manager`, `struct usdt_target`, `struct usdt_spec`, `struct bpf_link_usdt`; `usdt_manager_new/free()`, `usdt_manager_attach_usdt()`, `collect_usdt_targets()`, `parse_usdt_note()`, `parse_usdt_spec()`, and the architecture-specific `parse_usdt_arg()` implementations.
- Key logic/configuration: validates ELF kind/class/type/endianness; scans `.note.stapsdt` and optional `.stapsdt.base`; compensates for prelink base differences; translates virtual probe addresses to file offsets and optionally absolute IPs; supports BPF cookie and non-cookie fallback via IP-to-spec-ID map; deduplicates repeated spec strings within one attach operation.
- Dependencies: libelf/gelf, `/proc/<pid>/maps`, libbpf map/program/link APIs, feature detection (`kernel_supports`), hashmap, and architecture-specific register layout headers.
- Integration role: orchestrates attachment-time preparation so that BPF-side helpers in `usdt.bpf.h` can cheaply fetch arguments at runtime.
- Risks: shared-library attachment without PID is unsupported on kernels lacking BPF cookies; semaphore-backed probes require kernel refcount support; spec-ID reuse/free-list handling is stateful and link-lifetime dependent; architecture parsing support is selective and any unsupported spec form fails hard.
- Study notes: the file has two main halves: generic ELF/note/attach orchestration and per-architecture USDT argument parsers. The comments up front are unusually complete and worth reading before the code.

## `sources/libbpf/src/zip.c`
Purpose: implements minimal read-only ZIP archive parsing sufficient to locate entries and expose raw compressed/uncompressed payload bytes without decompression.

- Important symbols: packed structs `end_of_cd_record`, `cd_file_header`, `local_file_header`; `struct zip_archive`; functions `zip_archive_open()`, `zip_archive_close()`, `zip_archive_find_entry()`.
- Key logic/configuration: mmaps the whole archive, scans backward near EOF to find the end-of-central-directory record, rejects unsupported archive modes, walks central-directory headers by count, and resolves an entry back to its local file header and data offset.
- Dependencies: POSIX file APIs, `mmap`, integer types, and libbpf internal error-pointer conventions.
- Integration role: provides binary-tooling support for consuming ZIP-packaged artifacts from within libbpf without external unzip dependencies.
- Risks: explicitly rejects ZIP64, multipart archives, encryption, and streaming/data-descriptor entries; relies on packed, potentially unaligned structure reads; no decompression is performed, so callers must interpret `compression` correctly.
- Study notes: `check_access()` is the critical safety gate for all offset arithmetic; `find_cd()` and `get_entry_at_offset()` together define the supported ZIP subset.

## `sources/libbpf/src/zip.h`
Purpose: declares the opaque ZIP archive handle and the small API for opening archives and retrieving entry metadata/data slices.

- Important symbols: `struct zip_archive`, `struct zip_entry`, `zip_archive_open()`, `zip_archive_close()`, `zip_archive_find_entry()`.
- Key configuration: comments document the supported ZIP subset and the meaning of `compression`, `name`, `data`, and `data_offset`.
- Dependencies: Linux integer types only.
- Integration role: stable front door for the lightweight ZIP reader in `zip.c`.
- Risks: `zip_archive_open()` comment says it returns `NULL` on error, while the implementation in `zip.c` uses `ERR_PTR(...)`; that interface mismatch is notable for callers.
- Study notes: `zip_entry` exposes raw archive-backed pointers, so archive lifetime must outlive any use of returned entry data.

## `sources/llvm-project/clang/CMakeLists.txt`
Purpose: top-level Clang build configuration, covering standalone-vs-in-tree setup, toolchain discovery, optional feature toggles, install rules, test wiring, and bootstrap-stage orchestration.

- Important symbols/configuration: `CLANG_BUILT_STANDALONE`, `LLVM_INCLUDE_TESTS`, `CLANG_ENABLE_LIBXML2`, `CLANG_ENABLE_CIR`, `CLANG_DEFAULT_*` runtime/linker/sysroot settings, `CLANG_PLUGIN_SUPPORT`, `CLANG_INCLUDE_TESTS`, `CLANG_ENABLE_BOOTSTRAP`, and many cache variables passed through bootstrap stages.
- Dependencies: LLVM CMake modules (`AddLLVM`, `TableGen`, `HandleLLVMOptions`, etc.), Python3, optional LibXml2/Z3/Perl, platform-specific tools (`xcselect`, `llvm-ar`, `llvm-ranlib`, `lld`, `llvm-profdata`, etc.), and `ExternalProject` for bootstrap.
- Integration role: this is the build-system control plane for Clang itself, generating headers, wiring subdirectories (`lib`, `tools`, `runtime`, `test`, docs, examples), and shaping install/test/bootstrap behavior.
- Risks: large option surface means many cross-option fatal checks; bootstrap logic is complex and heavily platform-conditional; several deprecated or transitional knobs remain (`GCC_INSTALL_PREFIX`, `CLANG_FORCE_MATCHING_LIBCLANG_SOVERSION`).
- Study notes: the file has three big regimes worth separating mentally: standalone initialization, normal target/install/test setup, and optional multi-stage bootstrap via `ExternalProject_Add`.

## `sources/llvm-project/clang/bindings/python/clang/__init__.py`
Purpose: package initializer for Clang Python bindings.

- Important symbols: module docstring and `__all__ = ["cindex"]`.
- Dependencies: none beyond Python package import mechanics.
- Integration role: defines the exposed submodule surface for `clang` Python package consumers, pointing them to `cindex`.
- Risks: minimal; this file is purely packaging metadata.
- Study notes: no runtime logic here, just package-level documentation and export control.
