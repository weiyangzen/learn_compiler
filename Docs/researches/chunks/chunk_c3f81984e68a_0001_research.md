# Chunk Research: chunk_c3f81984e68a_0001

Source: `sources/linux/tools/lib/bpf/libbpf.c`
Line range: 1-9444

## Scope

This chunk covers the front half of libbpf's central ELF object loader. It defines the core in-memory model for `struct bpf_object`, `struct bpf_program`, `struct bpf_map`, extern descriptors, ELF section tracking, struct_ops state, and relocation descriptors. It also implements object opening from file or memory, ELF/BTF/BTF.ext collection, BTF-defined map parsing, global data and kconfig map initialization, extern discovery and resolution, CO-RE and non-CO-RE relocation, map creation/reuse/pinning, program load, verifier-log fixups, object prepare/load orchestration, and object/program/map pin APIs up to `bpf_object__unpin()`.

The chunk ends at line 9444 in the middle of `bpf_object__unpin()`. Cleanup, public accessors, SEC-definition tables, attach helpers, iterator APIs, map value APIs, link handling, and many section-definition callbacks continue in later chunks.

## APIs And Entry Points

- Logging/version APIs: `libbpf_set_print()`, `libbpf_print()`, `libbpf_set_strict_mode()`, `libbpf_major_version()`, `libbpf_minor_version()`, `libbpf_version_string()`. Printing is routed through an atomic global `__libbpf_pr`, with default stderr filtering controlled by `LIBBPF_LOG_LEVEL`.
- BTF helpers exported or shared inside libbpf: `skip_mods_and_typedefs()`, `btf_kind_str()`, `parse_btf_map_def()`, `bpf_core_essential_name_len()`, `bpf_core_free_cands()`, `bpf_core_add_cands()`, `bpf_core_types_are_compat()`, `bpf_core_types_match()`, `bpf_object__sanitize_btf()`.
- Object open/load APIs: `bpf_object__open_file()`, `bpf_object__open()`, `bpf_object__open_mem()`, `bpf_object__prepare()`, `bpf_object__load()`. The internal `bpf_object_open()` performs the full open-time pipeline and `bpf_object_load()` performs prepare plus program load.
- Map APIs in this chunk: `bpf_map__autocreate()`, `bpf_map__set_autocreate()`, `bpf_map__set_autoattach()`, `bpf_map__autoattach()`, `bpf_map__reuse_fd()`, `bpf_map__max_entries()`, `bpf_map__inner_map()`, `bpf_map__set_max_entries()`, `bpf_map__pin()`, `bpf_map__unpin()`, `bpf_map__set_pin_path()`, `bpf_map__pin_path()`, alias `bpf_map__get_pin_path()`, `bpf_map__is_pinned()`.
- Program/object pin APIs: `bpf_program__pin()`, `bpf_program__unpin()`, `bpf_object__pin_maps()`, `bpf_object__unpin_maps()`, `bpf_object__pin_programs()`, `bpf_object__unpin_programs()`, `bpf_object__pin()`, and the start of `bpf_object__unpin()`.
- Search/test-facing APIs: `bpf_object__find_program_by_name()` and `bpf_object_set_feat_cache()`.
- Internal syscall-heavy APIs: `bpf_object__create_maps()`, `bpf_object__load_progs()`, `bpf_object_load_prog()`, `bpf_object_prepare_token()`, `bpf_object__probe_loading()`, `bpf_object__sanitize_and_load_btf()`.

## Data Model And State

- `struct bpf_object` is the aggregate loader state. It owns object identity, license, kernel version, object state (`OBJ_OPEN`, `OBJ_PREPARED`, `OBJ_LOADED`), program/map arrays, extern descriptors, ELF parse state, BTF/BTF.ext/vmlinux/module BTFs, generated-loader state, optional kernel log buffer, fd arrays for module BTF references, token state, arena and jump-table data, and BPF FS token path.
- `struct bpf_program` tracks one ELF function/program: name, section, original section instruction range, mutable instruction image, relocation descriptors, verifier-log settings, load flags, inferred program type/attach type, attach BTF state, func/line info, hash, subprogram append offsets, autoload/autoattach, and exception callback index.
- `struct bpf_map` tracks user-defined maps, libbpf internal maps, map-in-map inner maps, struct_ops maps, arena maps, pin state, reuse state, mmap initialization image, BTF type IDs, initial map/prog slots, and exclusive-program hash state.
- `struct extern_desc` represents `.kconfig` and `.ksyms` externs. It stores ELF symbol index, local BTF IDs, weak/strong status, kconfig type/offset metadata, or ksym address/BTF/module-fd metadata.
- `struct elf_state` retains libelf handles, section descriptors, symbol/string table indices, special section indices, and raw data pointers used during open-time collection. `bpf_object__elf_finish()` deliberately invalidates these after open-time processing.
- Relocations are normalized into `struct reloc_desc` with `RELO_LD64`, `RELO_CALL`, `RELO_DATA`, `RELO_EXTERN_LD64`, `RELO_EXTERN_CALL`, `RELO_SUBPROG_ADDR`, `RELO_CORE`, and `RELO_INSN_ARRAY`.

State transitions are strict: open creates `OBJ_OPEN`; prepare may create kernel BTF/maps and leaves `OBJ_PREPARED`; load creates programs, initializes prog arrays and struct_ops values, then sets `OBJ_LOADED` even on failure after cleanup. Map mutators reject changes after creation/reuse through `map_is_created()`.

## Open-Time Control Flow

`bpf_object_open()` validates options, chooses file or memory input, creates `struct bpf_object`, stores logging/token/custom-BTF/kconfig options, then runs:

1. `bpf_object__elf_init()` validates a 64-bit relocatable BPF ELF, sets byte order, gets section string table, and opens either memory-backed or fd-backed ELF.
2. `bpf_object__elf_collect()` finds the symbol table, classifies sections, initializes license/version, collects program functions from executable sections, records `.maps`, `.BTF`, `.BTF.ext`, `.data*`, `.rodata*`, `.bss*`, struct_ops, arena, jump-table, and relocation sections. Programs are sorted by section and instruction offset.
3. `bpf_object__init_btf()` loads `.BTF` and `.BTF.ext`, sets pointer size to 8, and maps BTF.ext records back to ELF section indices.
4. `bpf_object__collect_externs()` scans undefined global/weak symbols, validates matching BTF extern VAR/FUNC entries under `.kconfig` or `.ksyms`, computes kconfig layout, rewrites ksym extern BTF into allocated variables/functions acceptable to the kernel, and adds dummy ksym variable metadata when needed.
5. `bpf_object_fixup_btf()` fixes DATASEC sizes and variable offsets from ELF symbols and handles hidden/internal visibility by marking VARs static.
6. `bpf_object__init_maps()` parses BTF-defined maps, creates internal `.data`, `.rodata`, `.bss`, `.kconfig`, and struct_ops maps.
7. `bpf_object_init_progs()` resolves each program section through `find_sec_def()` and optional section setup callbacks.
8. `bpf_object__collect_relos()` dispatches relocation sections to program, map, or struct_ops collectors and sorts relocation descriptors.

On success, ELF resources are released while copied instructions, BTF, maps, externs, and relocation descriptors remain in `bpf_object`.

## Map Handling

BTF map definitions are parsed by `parse_btf_map_def()`. It recognizes `type`, `max_entries`, `map_flags`, `numa_node`, `key_size`, `key`, `value_size`, `value`, `values`, `pinning`, and `map_extra`. The `values` member handles map-in-map and prog-array initialization slots and must be last. Ring buffers have `max_entries` rounded up to a page-size power-of-two multiple.

Internal maps are synthesized for global data. Names are generated by `internal_map_name()` with historical object-prefix behavior for `.data`, `.bss`, and `.rodata`, and direct truncation for custom dot sections. Internal arrays get anonymous mmap-backed initialization images; mmapable maps are identified by DATASEC VAR linkage.

Map creation uses placeholder fds from `create_placeholder_fd()` so relocation can patch stable fd numbers before real kernel maps exist. `bpf_object__create_map()` creates inner maps, attaches BTF IDs when supported, strips BTF from unsupported map types, handles struct_ops vmlinux value type IDs/module BTF fds, supports generated-loader emission, retries without BTF on failure, and swaps the placeholder fd to the real map fd with `reuse_fd()`.

`bpf_object__create_maps()` handles auto-create, pinned-map reuse, auto-pinning, internal map population/freeze/remap, arena mmap setup, and map-in-map initial slots. Prog-array initial slots are deferred until after programs load.

## Program And Relocation Flow

Program collection splits ELF executable sections by `STT_FUNC` symbols. Static programs outside `.text` are rejected. Section names starting with `?` make programs default to `autoload = false`.

Program relocations are collected by `bpf_object__collect_prog_relos()`, which maps ELF relocation offsets to owning `bpf_program` via sorted program ranges. `bpf_program__record_reloc()` classifies relocations into extern calls/loads, subprogram calls, subprogram addresses, generic maps, global data maps, arena data, and instruction-array jump tables.

CO-RE relocation is handled first in `bpf_object__relocate_core()`: optional custom BTF is parsed, candidate lists are cached by local type ID, target candidates are found in vmlinux first and module BTFs only if needed, relocations are recorded, and non-generated loading patches instructions immediately with `bpf_core_patch_insn()`.

Subprogram call relocation is recursive per entry program. `bpf_object__relocate_calls()` resets subprogram offsets for each main program, `bpf_object__reloc_code()` appends needed `.text` subprograms to the main program image, copies their relocation descriptors, relocates nested calls, updates func/line BTF.ext offsets, and rewrites call immediates. `RELO_SUBPROG_ADDR` marks `BPF_PSEUDO_FUNC` loads and is verified rather than patched in data relocation.

Data relocation (`bpf_object__relocate_data()`) patches map fd loads, map-value address loads, kconfig extern map offsets, ksym addresses or typed BTF IDs, kfunc call IDs and module BTF fd indices, and jump-table instruction-array maps. If a referenced map was intentionally not created, loads are poisoned with identifiable invalid helper calls so verifier log fixups can explain the missing map.

Generated-loader mode does not issue normal syscalls for maps/progs/BTF. Instead this chunk records BTF, map, program, extern, and CO-RE operations into `obj->gen_loader`, assumes feature support, and keeps placeholder fds only as internal validity tokens.

## BTF, Externs, And Kernel Feature Handling

BTF is required if BTF maps, struct_ops, or externs require it. `bpf_object__sanitize_btf()` rewrites unsupported BTF kinds or metadata based on feature probes: VAR/DATASEC, FUNC/FUNC_PROTO/global funcs, FLOAT, DECL_TAG, TYPE_TAG, ENUM64, question-mark DATASEC names, and newer BTF layout information. Sanitization clones BTF so the original remains usable by libbpf.

`bpf_object__load_vmlinux_btf()` loads vmlinux BTF only when needed by CO-RE, typed ksyms, struct_ops, LSM, or tracing programs. Module BTFs are lazily loaded by iterating kernel BTF IDs, skipping vmlinux, and storing fd/name/BTF objects for later candidate or ksym lookup.

Kconfig extern resolution supports real `CONFIG_*` values from supplied memory, `/boot/config-$(uname -r)`, or `/proc/config.gz`, plus virtual `LINUX_KERNEL_VERSION`, `LINUX_HAS_BPF_COOKIE`, and `LINUX_HAS_SYSCALL_WRAPPER`. Strong unresolved externs fail load; weak unresolved externs default to zero.

Ksym resolution has two paths: typeless variable ksyms use `/proc/kallsyms`; typed variables and functions use vmlinux/module BTF matching and compatibility checks. Module kfuncs populate `obj->fd_array` and `ext->ksym.btf_fd_idx` for verifier-visible module BTF references.

## Prepare And Load Flow

`bpf_object_prepare()` is the major preparation pipeline:

1. Prepare optional or mandatory BPF token.
2. Probe trivial program loading and bump memlock.
3. Load vmlinux BTF if needed.
4. Resolve externs.
5. Sanitize internal map mmap flags for kernel support.
6. Initialize kernel struct_ops maps and adjust referenced struct_ops program autoload.
7. Relocate CO-RE, calls, data, jump tables, exception callbacks, and BTF.ext info.
8. Sanitize and load object BTF.
9. Create/reuse/populate/pin maps.
10. Sanitize helper calls in programs for older kernels.

`bpf_object_load()` checks one-shot state and native endianness, prepares if necessary, loads non-subprogram autoloaded programs through `bpf_object__load_progs()`, initializes prog-array slots, writes loaded program fds into struct_ops kernel value data, finalizes generated-loader output when applicable, frees transient BTF/module fd arrays, and cleans up pins/fds on failure.

`bpf_object_load_prog()` builds `bpf_prog_load_opts`, validates type-specific requirements, injects BTF func/line info, token fd, fd array, section-specific prepare-load callback effects, and handles verifier logging. It retries once with logging if initial load fails, expands owned log buffers on `ENOSPC`, post-processes verifier logs for poisoned CO-RE/map/kfunc failures, and binds rodata maps to loaded programs when the kernel supports map binding.

## Pinning

Pinning helpers create parent directories, verify target directories live on bpffs via `statfs()` and `BPF_FS_MAGIC`, and call `bpf_obj_pin()`/`unlink()`. Object-level map pinning skips non-autocreated maps, can derive sanitized names from a root path, and rolls back already pinned maps on failure. Object-level program pinning requires `OBJ_LOADED` and similarly rolls back already pinned programs. `bpf_object__pin()` pins maps first, then programs, and unpins maps if program pinning fails.

## Dependencies

- System and kernel APIs: libelf/gelf, zlib, `mmap`, `statfs`, `rlimit`, `fcntl`, `/proc/kallsyms`, `/proc/<pid>/fdinfo`, `/boot/config-*`, `/proc/config.gz`, BPF syscalls through wrappers such as `bpf_map_create`, `bpf_prog_load`, `bpf_btf_get_next_id`, `bpf_btf_get_fd_by_id`, `bpf_token_create`, `bpf_obj_get`, `bpf_obj_pin`, `bpf_map_update_elem`, `bpf_map_freeze`, and `bpf_prog_bind_map`.
- Internal libbpf headers and helpers: `libbpf.h`, `bpf.h`, `btf.h`, `libbpf_internal.h`, `hashmap.h`, `bpf_gen_internal.h`, `zip.h`; functions/macros such as `OPTS_GET`, `OPTS_VALID`, `libbpf_ensure_mem`, `libbpf_reallocarray`, `reuse_fd`, `ensure_good_fd`, `sys_memfd_create`, `bump_rlimit_memlock`, `feat_supported`, `btf_ext` iteration macros, CO-RE calculation/patch helpers, BTF constructors/parsers, and SHA-256 hashing.
- Later-chunk dependencies visible here: `find_sec_def()`, `bpf_map__is_internal()`, `bpf_object__find_map_by_name()`, `bpf_program__fd()`, `bpf_object__prev_map()`, `bpf_object__prev_program()`, `bpf_object__close()`, section definition callback functions, and `libbpf_find_attach_btf_id()` are referenced but defined after this chunk or in other files.

## Risks And Edge Cases

- Placeholder fd reuse is central and fragile: relocations patch placeholder fd values before real map creation; failures in `reuse_fd()` or premature fd closure can invalidate already-relocated instructions.
- Several pointer arithmetic paths use void-pointer GNU extensions and rely on BPF pointer size being exactly 8 while host pointer size may differ for `.maps` relocation slot arrays.
- BTF manipulation invalidates type/string pointers after additions; cloning/fixup code explicitly refetches pointers, but this remains error-prone.
- Weak subprograms and linker-eliminated functions are intentionally skipped in relocation and CO-RE paths. Incorrect range mapping would silently drop or misattribute relocations.
- Generated-loader mode assumes latest kernel support and uses placeholder fds as fake validity markers; code paths must not accidentally issue real syscalls with those placeholders.
- Error cleanup is distributed: open-time failure calls `bpf_object__close()` from a later chunk; prepare/load failure unpins auto-pinned maps, unloads maps/programs, and may set state to `OBJ_LOADED` even after failure to prevent retry.
- Verifier log fixups depend on exact kernel log text patterns and poison constants; kernel message changes can reduce diagnostic quality without changing actual load behavior.
- Kconfig and kallsyms parsing depends on host files and permissions. Missing config/kallsyms or ambiguous symbol resolution fails strong externs and may silently zero weak externs.
- Struct_ops setup depends on kernel/module BTF shape matching local struct fields. Missing nonzero fields, bitfields, type kind mismatches, or invalid program reuse produce hard failures.
- Arena and jump-table support has strict bounds/alignment checks; arena globals require an explicit ARENA map and only one arena map is supported.
- Pinning assumes bpffs and sanitized path names for object-level map pinning. Program pinning does not sanitize program names in this chunk.

## Unresolved Cross-Chunk References

- `bpf_object__unpin()` begins at line 9443 and is incomplete in this chunk; its implementation continues immediately after the range.
- Destruction and final cleanup are referenced but not included here: `bpf_map__destroy()` and `bpf_object__close()` start after line 9444.
- Public map/program accessors and mutators after load are mostly outside this chunk.
- SEC-definition table and `find_sec_def()` are only forward-declared here; actual section matching, attach callbacks, and handler registration are later.
- `libbpf_find_attach_btf_id()` is forward-declared here and implemented later; BTF attach target resolution depends on that later logic.
- Iteration macros/functions used by object-level pin rollback (`bpf_object__prev_map`, `bpf_object__prev_program`) are not defined in this visible range.
- Struct_ops relocation collection is forward-declared and partially referenced; its implementation details may be later in the file or outside the captured snippets.
