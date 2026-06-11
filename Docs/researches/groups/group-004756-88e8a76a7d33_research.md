## `sources/libbpf/src/btf_dump.c`
Purpose: implements libbpf’s BTF-to-C rendering and typed data pretty-printer. It converts BTF graphs into compilable C declarations/definitions and can also render raw typed data using BTF layout metadata.

Important symbols/configuration:
- `struct btf_dump` holds the active BTF, callback printer, per-type state (`type_states`, `cached_names`), dependency queues/stacks, and name-dedup maps.
- `btf_dump__new()`, `btf_dump__free()`, `btf_dump__dump_type()` are the main lifecycle/type-emission APIs.
- `btf_dump_order_type()` does the dependency/topological analysis, distinguishing strong vs weak dependencies to decide when forward declarations are sufficient.
- `btf_dump_emit_type()` and `btf_dump_emit_type_decl()/btf_dump_emit_type_chain()` generate actual C syntax, including nested pointers, arrays, function pointers, typedefs, inline anonymous composites, tags, and modifiers.
- `btf_dump__dump_type_data()` plus helpers (`btf_dump_*_data`) render runtime values for ints/floats/enums/arrays/structs/vars/datasecs, honoring options like compact mode, string rendering, and skipping zeroes.

Dependencies:
- Heavy use of BTF accessors from `btf.h` and libbpf helpers from `libbpf_internal.h`.
- Uses local `hashmap` for duplicate-name tracking across type names and identifiers.
- Depends on Linux BTF semantics (`linux/btf.h`) and endianness/alignment rules.

Integration role:
- Central formatting backend for header generation, diagnostics, and typed-value display from BTF metadata.
- Bridges kernel/libbpf BTF representation to user-facing C text and structured data output.

Risks:
- Complex cycle handling in `btf_dump_order_type()`/`btf_dump_emit_type()` is easy to regress, especially around anonymous composites, typedef chains, and pointer-vs-embedded semantics.
- Data dumping mixes alignment, endian, bitfield, and partial-buffer logic; malformed BTF or mis-sized buffers can trigger subtle formatting or bounds issues.
- Name deduplication is stateful across emitted types; consumers relying on stable names need to account for suffixing like `___N`.

Study notes:
- Read in three layers: type ordering, declaration emission, then typed-data dumping.
- The strong/weak dependency rule around pointers and anonymous composites is the key design idea.
- The file also encodes compatibility quirks for GCC/Clang and special cases like `__builtin_va_list`, enum sizing attributes, and missing Arm poly aliases.

## `sources/libbpf/src/btf_iter.c`
Purpose: provides a compact iterator over BTF fields that are type-ID references or string-offset references, abstracting over BTF kind-specific layouts.

Important symbols/configuration:
- `btf_field_iter_init()` selects iteration descriptors for `BTF_FIELD_ITER_IDS` or `BTF_FIELD_ITER_STRS`.
- `struct btf_field_desc` usage is table-driven: per-type fixed offsets in `struct btf_type`, plus per-member offsets/stride for structs, enums, func protos, datasecs, etc.
- `btf_field_iter_next()` walks first the type-level offsets, then per-member offsets.

Dependencies:
- Depends on BTF layout definitions/macros from `btf.h` or kernel headers.
- Used by code that needs generic BTF rewriting without hand-coding each kind.

Integration role:
- Shared utility for relocation/rewrite passes, especially `btf_relocate.c`, where every embedded type ID or string offset must be updated consistently.

Risks:
- Iterator correctness relies on exact packed layout assumptions for BTF records; any change in supported kinds or member structs requires updating descriptors.
- Unsupported/new BTF kinds return `-EINVAL`, so callers must treat this as version-sensitive infrastructure.

Study notes:
- This file is intentionally small but important: it turns BTF rewriting into generic iteration instead of duplicated per-kind mutation code.
- Compare the `IDS` and `STRS` cases side by side; that shows exactly which fields libbpf considers relocatable.

## `sources/libbpf/src/btf_relocate.c`
Purpose: relocates split BTF built against a distilled base BTF so it instead references a real base BTF, rewriting both type IDs and string offsets.

Important symbols/configuration:
- `struct btf_relocate` stores the working context: source BTF, distilled base BTF, destination base BTF, type/string counts, and mapping tables (`id_map`, `str_map`).
- `btf_relocate()` is the public entry point. It validates distilled base BTF, builds ID/string maps, rewrites split-BTF IDs/strings, then swaps the base BTF pointer.
- `btf_relocate_map_distilled_base()` is the main matching algorithm: sort distilled types by `<name,size>`, scan real base types, and assign compatible matches.
- `BTF_IS_EMBEDDED` is a temporary sentinel marking distilled base composites that are embedded inside split composites and therefore require size-compatible relocation.
- `btf_field_iter_*` helpers are used to generically rewrite all embedded IDs/strings.

Dependencies:
- Uses `btf_iter.c` iteration API, BTF accessors/macros, and either kernel or userspace shims depending on `__KERNEL__`.
- Relies on exact BTF kind compatibility rules, especially for fwds, enums vs enum64, and struct/union matching.

Integration role:
- Supports ABI-sensitive BTF portability where split BTF must be rebound from a minimal “distilled” type universe to an actual base BTF on the target system.

Risks:
- Matching is primarily name-based with selective size disambiguation; ambiguous duplicate named composites in base BTF can make relocation fail intentionally.
- Embedded composite handling is subtle: size checks are enforced only in specific embedding cases, so incorrect marking would break layout safety.
- Error path in `btf_relocate_rewrite_strs()` logs `btf__str_by_offset(..., off)` when `off` is still zero, which looks suspicious for diagnostics quality.

Study notes:
- The key concept is separation of distilled base types from split types, then remapping both namespaces.
- Read `btf_relocate_map_distilled_base()` first; the rest is mostly validation and mechanical rewrite.

## `sources/libbpf/src/elf.c`
Purpose: ELF utility layer for opening ELF files and resolving symbol offsets for uprobes and other symbol-based attachment flows.

Important symbols/configuration:
- `elf_open()`/`elf_close()` wrap libelf setup and lifetime.
- `struct elf_sym_iter` plus `elf_sym_iter_new()`/`elf_sym_iter_next()` abstract iteration over `SHT_DYNSYM` or `SHT_SYMTAB`, optionally with GNU versioning metadata (`SHT_GNU_versym`, `SHT_GNU_verdef`).
- `elf_find_func_offset()` resolves one function symbol, handling versioned names (`foo@VER`, `foo@@VER`) and weak/non-weak ambiguity.
- `elf_resolve_syms_offsets()` resolves a fixed list of symbols efficiently via sorted lookup.
- `elf_resolve_pattern_offsets()` resolves all function offsets matching a glob.

Dependencies:
- Depends on `libelf`/`gelf` and libbpf internal helpers like `glob_match`, `libbpf_ensure_mem`, and logging.
- Uses section-header address/offset translation to convert symbol VAs into file offsets expected by uprobe APIs.

Integration role:
- Backend for libbpf features that need robust symbol lookup in executables/shared libraries, especially uprobe and USDT attachment.

Risks:
- Symbol ambiguity handling prefers one non-weak definition; binaries with multiple real matches error out.
- Version handling differs for dynsym vs symtab; callers must pass the right symbol spelling if they care about specific versions.
- Offset `0` is treated as invalid in practice, which is correct for shared-library probing semantics but worth remembering for odd binaries.

Study notes:
- The critical helper is `elf_sym_offset()`: it explains why raw `st_value` is not enough for uprobes.
- Search order differs by API: single lookup prefers `DYNSYM` first; pattern lookup prefers `SYMTAB` first to avoid duplicates once something is found.

## `sources/libbpf/src/features.c`
Purpose: kernel capability probing layer. It loads tiny BPF/BTF test cases and caches whether specific kernel/libbpf-relevant features are supported.

Important symbols/configuration:
- `feat_supported()` is the cached public probe wrapper over `feature_probes[]`.
- `feature_probes[]` maps `enum kern_feature_id` to human-readable descriptions and concrete probe functions.
- Probe helpers cover BPF program/map attributes, BTF kinds (`FLOAT`, `DECL_TAG`, `TYPE_TAG`, `ENUM64`, `LAYOUT`), helpers (`probe_read_kernel`, attach cookie), links (`perf`, multi-uprobe), `prog_bind_map`, module BTF, `uprobe()` syscall, etc.
- Most probes accept `token_fd` and set `BPF_F_TOKEN_FD` when needed, so the same framework works with BPF token-based privilege delegation.

Dependencies:
- Uses libbpf program/map/BTF loaders and raw BPF instruction macros.
- Depends on kernel behavior details and verifier error strings for some feature detection, notably `probe_ldimm64_full_range_off()`.

Integration role:
- Central runtime feature gate for libbpf behavior selection and compatibility fallbacks.

Risks:
- Some probes infer support from specific failure modes or verifier log substrings; that is inherently brittle across kernel behavior changes.
- Negative probe errors are collapsed into “missing” after warning, so transient environmental issues can look like lack of support.
- The cache is process-global by default; mixed privilege/token contexts need explicit cache management.

Study notes:
- This file encodes a lot of practical kernel-ABI knowledge in minimal repro form.
- `probe_uprobe_multi_link()` is a good example of probing not just presence but semantic correctness of a feature.

## `sources/libbpf/src/gen_loader.c`
Purpose: generates an in-kernel BPF “loader program” plus associated blob data that can create maps, load BTF/programs, apply relocations, populate maps, and return resulting FDs through a structured context.

Important symbols/configuration:
- `struct loader_stack` defines on-stack scratch state used by the generated loader (`btf_fd`, `inner_map_fd`, `prog_fd[]`).
- `struct bpf_gen` state is built up via `emit()`/`emit2()` and `add_data()` into instruction and data blobs.
- `bpf_gen__init()` emits prologue, stack zeroing, and a centralized cleanup/error path.
- `bpf_gen__load_btf()`, `bpf_gen__map_create()`, `bpf_gen__prog_load()`, `bpf_gen__map_update_elem()`, `bpf_gen__populate_outer_map()`, `bpf_gen__map_freeze()` each synthesize the corresponding syscall payloads and helper calls.
- Relocation machinery (`bpf_gen__record_extern()`, `emit_relos()`, `emit_relo_*()`) rewrites loader-side instruction blobs for typed/typeless ksyms and kfuncs.
- Optional signature logic (`emit_signature_match()`, `compute_sha_update_offsets()`) embeds a SHA-256 over the data blob into the generated loader.

Dependencies:
- Uses raw BPF instruction macros, libbpf hashing/SHA helpers, BTF helper naming, and skeleton/internal generator structures from `bpf_gen_internal.h` and `skel_internal.h`.
- Sensitive to target endianness via `tgt_endian()` and explicit bswap helpers for `bpf_attr`, insns, func/line/core relo info.

Integration role:
- Core of libbpf’s generated skeleton loader path: it serializes complex userspace loading logic into a self-contained BPF program that can execute kernel-side.

Risks:
- Instruction-offset math is critical; cleanup jumps and hash-patch offsets can fail with `-ERANGE` when branches exceed simm16 range.
- FD bookkeeping is capped (`MAX_USED_MAPS`, `MAX_USED_PROGS`, `MAX_KFUNC_DESCS`); large generated objects can exceed hardcoded limits.
- Relocation reuse logic is subtle: correctness depends on deduplicating by symbol identity and on properly closing module BTF FDs after program load.
- The generator mutates embedded blobs for target endian and relocation state; debugging failures requires tracking both host-side and target-side representations.

Study notes:
- Read as a code generator, not as direct loading logic. Most functions emit instructions that later perform the real work.
- The three key axes are blob layout, emitted helper/syscall sequences, and post-processing of relocations/hash placeholders.

## `sources/libbpf/src/hashmap.c`
Purpose: implements a generic, non-thread-safe chained hash map for long-sized keys/values or pointer-sized payloads.

Important symbols/configuration:
- `hashmap__init()`, `hashmap__new()`, `hashmap__clear()`, `hashmap__free()` manage lifecycle.
- `hashmap_insert()` supports multiple insertion strategies: add, set, update, append.
- `hashmap_find()` and `hashmap_delete()` provide lookup/removal.
- Internal helpers `hashmap_grow()`, `hashmap_find_entry()`, `hashmap_add_entry()`, `hashmap_del_entry()` manage bucket chains and resizing.
- Growth policy starts at 4 buckets and expands when load would exceed 75%.

Dependencies:
- Uses callback-supplied hash/equality functions and the public macros/types from `hashmap.h`.
- Used elsewhere in this subset by `btf_dump.c` for duplicate-name tracking.

Integration role:
- Small reusable container for libbpf internals where pointer-or-integer polymorphism is enough and thread safety is not required.

Risks:
- No thread safety, no shrink-on-delete, and append mode intentionally allows duplicate keys.
- `hashmap__clear()` frees only the entry nodes; ownership of pointed-to keys/values is caller-defined and must be handled externally.
- `hashmap_insert()` computes the initial bucket hash before possible growth, then recomputes after growth; that logic is correct but easy to break if modified.

Study notes:
- The implementation is intentionally minimal; most type safety lives in the header macros.
- `HASHMAP_APPEND` effectively turns the structure into a multimap by prepending duplicates in the same bucket chain.

## `sources/libbpf/src/hashmap.h`
Purpose: public/internal interface for the generic hashmap, including hashing helpers, polymorphic macros, entry/map structs, and iteration helpers.

Important symbols/configuration:
- `hash_bits()` applies multiplicative hashing and selects upper bits; architecture-dependent constants are chosen based on `size_t` width.
- `str_hash()` is the built-in C-string hash used by clients like `btf_dump.c`.
- `struct hashmap_entry` stores `key/value` as unions of `long` and pointer forms.
- `enum hashmap_insert_strategy` defines add/set/update/append semantics.
- Macro layer (`hashmap__insert`, `hashmap__find`, `hashmap__delete`, iterator macros) hides casting and enforces pointer-size compatibility through `hashmap_cast_ptr()`.

Dependencies:
- Pure header dependency for clients; implementation lives in `hashmap.c`.

Integration role:
- Gives libbpf call sites a low-overhead generic map API without templates or duplicated typed containers.

Risks:
- The API assumes keys/values fit into `long`; it is not suitable for arbitrary-width payloads.
- `hashmap_cast_ptr()` relies on compile-time size checks and macro casting; misuse can still be subtle at call sites.
- Iteration macros expose raw bucket chains, so deletion/update during iteration requires the `_safe` variants.

Study notes:
- The header explains the intended polymorphism model clearly; read the macro comments before reading call sites.
- `hashmap__for_each_key_entry()` is important for append/multimap use cases, where plain `find` only returns the most recently inserted matching entry.
