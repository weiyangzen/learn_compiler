# Chunk Research: chunk_954999b8ba46_0002

Source: `sources/linux/tools/lib/bpf/libbpf.c`
Line range: 9445-14771

## Scope

This chunk covers the late public API surface of libbpf's oversized implementation file: BPF object teardown, object/program/map accessors and mutators, section definition registration and lookup, BTF attach-target lookup, map element wrappers, `bpf_link` lifecycle, kprobe/uprobe/USDT/tracepoint/raw tracepoint/tracing/cgroup/netns/sockmap/XDP/tcx/netkit/freplace/iterator/netfilter attach helpers, struct_ops attachment, perf buffer management, CPU mask parsing, and skeleton/subskeleton lifecycle helpers.

## APIs And Entry Points

- Object lifecycle and accessors:
  - `bpf_object__close()` tears down an object and all owned resources, including ELF state, loaded FDs, BTF/BTF.ext, maps, programs, extern metadata, feature cache, token path/FD, arena data, jump table data/maps, USDT manager, and generated-loader state.
  - `bpf_object__name()`, `bpf_object__kversion()`, `bpf_object__token_fd()`, `bpf_object__btf()`, `bpf_object__btf_fd()`, `bpf_object__set_kversion()`, and `bpf_object__gen_loader()` expose object metadata and pre-load configuration.
- Program APIs:
  - Program iteration uses `bpf_object__next_program()` / `bpf_object__prev_program()` over `obj->programs`, skipping subprograms.
  - Accessors/mutators include section/name/autoload/autoattach/insns/fd/type/expected attach type/flags/log settings/func info/line info.
  - `bpf_program__set_insns()` reallocates program instructions before object load.
  - `bpf_program__clone()` loads another copy of a prepared program, combining caller `bpf_prog_load_opts` with stored program/object defaults and optional section `prog_prepare_load_fn`.
  - `bpf_program__set_attach_target()` resolves or defers BTF attach target selection for ext/tracing-like programs.
  - `bpf_program__assoc_struct_ops()` associates an already loaded non-struct_ops program with a struct_ops map through `bpf_prog_assoc_struct_ops()`.
- Section definition APIs:
  - Built-in `section_defs[]` maps `SEC()` prefixes to `enum bpf_prog_type`, `enum bpf_attach_type`, flags such as `SEC_ATTACH_BTF`, `SEC_SLEEPABLE`, `SEC_USDT`, `SEC_XDP_FRAGS`, and optional attach callbacks.
  - `libbpf_register_prog_handler()` / `libbpf_unregister_prog_handler()` manage global custom handlers and one optional fallback handler.
  - `libbpf_prog_type_by_name()` and `libbpf_attach_type_by_name()` expose section-name inference.
  - `libbpf_bpf_attach_type_str()`, `libbpf_bpf_link_type_str()`, `libbpf_bpf_map_type_str()`, and `libbpf_bpf_prog_type_str()` return enum display names from arrays declared outside this chunk.
- Map APIs:
  - Map accessors/mutators expose FD, user-visible name, type, flags, extra, NUMA node, key/value sizes, BTF type IDs, initial value, internal status, ifindex, inner-map FD, and exclusive program.
  - Map iteration/search uses `bpf_object__next_map()`, `bpf_object__prev_map()`, `bpf_object__find_map_by_name()`, and `bpf_object__find_map_fd_by_name()`.
  - Element wrappers `bpf_map__lookup_elem()`, `bpf_map__update_elem()`, `bpf_map__delete_elem()`, `bpf_map__lookup_and_delete_elem()`, and `bpf_map__get_next_key()` validate key/value sizes before forwarding to syscall wrappers.
- Link APIs:
  - `bpf_link__update_program()`, `bpf_link__disconnect()`, `bpf_link__destroy()`, `bpf_link__fd()`, `bpf_link__pin_path()`, `bpf_link__open()`, `bpf_link__detach()`, `bpf_link__pin()`, and `bpf_link__unpin()` manage link handles, pinning, and detachment.
  - Attach APIs include perf event, kprobe, ksyscall, kprobe multi/session, uprobe multi, uprobe, USDT, tracepoint, raw tracepoint, BTF-ID tracing/LSM, cgroup, netns, sockmap, XDP, cgroup opts, tcx, netkit, freplace, iterator, netfilter, and generic `bpf_program__attach()`.
  - Struct ops link APIs include `bpf_map__attach_struct_ops()` and `bpf_link__update_map()`.
- Perf buffer APIs:
  - `perf_buffer__new()`, `perf_buffer__new_raw()`, `perf_buffer__free()`, `perf_buffer__epoll_fd()`, `perf_buffer__poll()`, `perf_buffer__buffer_cnt()`, `perf_buffer__buffer_fd()`, `perf_buffer__buffer()`, `perf_buffer__consume_buffer()`, and `perf_buffer__consume()`.
- CPU and skeleton APIs:
  - `parse_cpu_mask_str()`, `parse_cpu_mask_file()`, and `libbpf_num_possible_cpus()` parse sysfs CPU masks.
  - `bpf_object__open_skeleton()`, `bpf_object__open_subskeleton()`, `bpf_object__destroy_subskeleton()`, `bpf_object__load_skeleton()`, `bpf_object__attach_skeleton()`, `bpf_object__detach_skeleton()`, and `bpf_object__destroy_skeleton()` implement generated skeleton lifecycle.

## Control Flow

- Object teardown starts at `bpf_object__close()`. It returns immediately for `NULL`/ERR pointers, performs post-load cleanup for prepared-but-not-loaded objects, frees auxiliary managers/loaders/ELF state, unloads kernel resources, frees BTF data, destroys each map with `bpf_map__destroy()`, exits each program through `bpf_program__exit()`, closes token/jump-table FDs, then frees `obj`.
- Program and map setters are mostly guarded by load/create state. Program type, instructions, flags, attach type, and log settings reject changes after `OBJ_LOADED`; map type/flags/extra/NUMA/key/value/ifindex reject changes once `map_is_created(map)` is true.
- `bpf_program__clone()` forms a load attribute in phases: validate program/options/state, seed load options from caller or stored defaults, optionally attach token flag, attach BTF func/line metadata only when kernel feature checks allow it, run section-specific prepare callback, re-apply caller overrides for attach fields, then call `bpf_prog_load()`.
- Section lookup checks custom definitions first, then built-ins, then optional fallback. Matching treats definitions ending in `/` as strict prefixes, ending in `+` as exact-or-`/`-extended matches, and others as exact matches.
- Struct ops relocation collection walks ELF relocation entries, finds the owning struct_ops map by section offset, validates the relocated member is a function pointer, resolves the target program by section/instruction index, enforces `BPF_PROG_TYPE_STRUCT_OPS`, records it in `st_ops->progs[]`, and stores the `struct bpf_program *` in the map's shadow data.
- BTF attach resolution handles program BTF for freplace/ext or `attach_prog_fd`, otherwise kernel/module BTF. Module-qualified names split at `module:function`; generated loader mode records the target and uses placeholder ID `1`.
- Probe attach flow splits into single perf-event probes and multi-link probes:
  - Single kprobes/uprobes use modern PMU files under `/sys/bus/event_source/devices/{kprobe,uprobe}` when available, otherwise create/remove legacy tracefs events under kprobe/uprobe event files.
  - Attach mode options can force legacy, force ioctl perf attach, or require real BPF links.
  - Modern multi kprobe/uprobe/session attach paths validate mutually exclusive inputs, resolve patterns or symbol offsets, fill `bpf_link_create_opts`, allocate a plain `bpf_link`, and call `bpf_link_create()`.
- Tracepoint attach opens a perf event using tracefs event ID, then delegates to perf-event attach. Raw tracepoint opens through `bpf_raw_tracepoint_open_opts()`. BTF-ID tracing/LSM uses `bpf_link_create()` with expected attach type.
- Generic FD-target attachment funnels cgroup/netns/sockmap/XDP/tcx/netkit through `bpf_program_attach_fd()`, which validates a loaded program, allocates `bpf_link`, calls `bpf_link_create()`, and stores the returned link FD.
- `bpf_program__attach()` requires a section attach callback and loaded program, then treats a callback returning success but `NULL` link as unsupported for explicit attach. Skeleton attach differs: it silently skips callback-success/`NULL` links for partially specified auto-attach sections.
- Perf buffer construction validates power-of-two page count, best-effort validates map type, creates epoll, decides CPU count from explicit opts or `libbpf_num_possible_cpus()`, skips offline CPUs for default mode, opens one perf event per CPU, mmaps ring pages, updates the perf-event-array map, and registers each FD with epoll.
- Perf buffer polling waits on epoll and processes records with `perf_event_read_simple()`, which copies wrapped records into scratch memory and advances `data_tail`. Raw event callbacks override sample/lost callback parsing.
- Skeleton opening loads object bytes with `bpf_object_open()`, then populates generated map/program pointers by name. Loading invokes `bpf_object__load()` and fills mmap pointers. Attaching walks autoload/autoattach programs and attachable struct_ops maps. Detach destroys all stored links; destroy detaches, closes the object, and frees skeleton arrays.

## State And Data

- Global custom-section handler state:
  - `custom_sec_defs`, `custom_sec_def_cnt`, `custom_fallback_def`, `has_custom_fallback_def`, and `last_custom_sec_def_handler_id` are process-global and updated without locking in this chunk.
- `struct bpf_object` state touched here includes `state`, `name`, `kern_version`, `token_fd`, `token_path`, `btf`, `btf_vmlinux`, `btf_ext`, `btf_modules`, `gen_loader`, `maps`, `programs`, extern arrays, USDT manager, arena memory, jump table memory/maps, feature cache, and FD arrays.
- `struct bpf_program` state includes `obj`, `name`, `sec_name`, `autoload`, `autoattach`, `insns`, `insns_cnt`, FD, type, expected attach type, flags, ifindex, log buffer/size/level, func/line info, BTF attach IDs/FDS, attach program FD, and `sec_def`.
- `struct bpf_map` state includes user/kernel names, FD, `def`, libbpf map kind, mmap pointer, inner-map metadata, initial slots, struct_ops data/prog arrays, BTF type IDs, ifindex, exclusive program, autocreate/autoattach, and pin path.
- `struct bpf_link` is an ownership wrapper around a kernel link/perf FD plus callbacks. Some links are embedded in `struct bpf_link_perf` or `struct bpf_link_struct_ops` to track extra FDs, legacy probe names, and struct_ops map FD.
- Perf buffer state is split between `struct perf_buffer`, per-CPU `struct perf_cpu_buf`, and epoll event arrays. The perf-event-array map is mutated to point keys at CPU perf FDs and later deleted during free.
- CPU count is cached in a static `cpus` inside `libbpf_num_possible_cpus()` with `READ_ONCE()`/`WRITE_ONCE()`.
- Skeleton structs are caller/generated layouts with size fields (`map_skel_sz`, `prog_skel_sz`, `var_skel_sz`) used for backward-compatible pointer arithmetic.

## Dependencies

- Internal helpers/macros used but defined outside this chunk include `libbpf_err()`, `libbpf_err_ptr()`, `libbpf_ptr()`, `OPTS_VALID`, `OPTS_GET`, `LIBBPF_OPTS`, `DECLARE_LIBBPF_OPTS`, `IS_ERR`, `IS_ERR_OR_NULL`, `PTR_ERR`, `zfree`, `zclose`, `errstr`, `pr_warn`, `pr_debug`, `array_map_mmap_sz`, `bpf_map_mmap_sz`, `bpf_map_mmap_resize`, `map_is_created`, `kernel_supports`, `prog_is_subprog`, `bpf_program__exit`, `bpf_object_post_load_cleanup`, `bpf_object_unload`, `bpf_object__elf_finish`, `bpf_object__load()`, `bpf_object_open()`, `bpf_object__load_vmlinux_btf()`, `load_module_btfs()`, and `libbpf_ensure_mem()`.
- Kernel-facing wrappers/syscalls include `bpf_prog_load`, `bpf_link_create`, `bpf_link_update`, `bpf_link_detach`, `bpf_obj_get`, `bpf_obj_pin`, `bpf_map_*`, `bpf_prog_get_info_by_fd`, `bpf_raw_tracepoint_open_opts`, `bpf_prog_assoc_struct_ops`, `perf_event_open`, `ioctl(PERF_EVENT_IOC_*)`, `mmap`, `munmap`, `epoll_*`, and sysfs/tracefs file I/O.
- BTF/ELF/zip dependencies include `btf__*`, `btf_ext__free`, `btf_load_from_kernel`, `btf_type_by_id`, `btf_is_*`, `btf_vlen`, `btf_array`, `btf__resolve_size`, `btf__add_array`, `elf_*`, `elf_find_func_offset*`, `elf_resolve_*`, and `zip_archive_*`.
- Probe attach behavior depends on host filesystems:
  - `/sys/bus/event_source/devices/kprobe/*`
  - `/sys/bus/event_source/devices/uprobe/*`
  - `/sys/kernel/debug/tracing` or `/sys/kernel/tracing`
  - tracefs event ID and available filter function files
  - `/sys/devices/system/cpu/{online,possible}`
- USDT attach depends on `usdt_manager_new()`, `usdt_manager_attach_usdt()`, and `usdt_manager_free()` outside this chunk.
- Enum name helpers depend on arrays `attach_type_name`, `link_type_name`, `map_type_name`, and `prog_type_name` declared earlier.

## Risks And Edge Cases

- Custom section handler globals are not synchronized. Concurrent registration/unregistration and section lookup could race in multithreaded applications.
- `libbpf_register_prog_handler()` can leak `sec_def->sec` if allocation succeeds but later state update is interrupted only by future code changes; current code has no later failing path after `strdup()`, but the pattern is fragile.
- Many public accessors assume non-`NULL` inputs (`bpf_object__token_fd()`, `bpf_object__btf_fd()`, most program accessors, most map setters). Caller misuse can dereference `NULL`; only selected APIs validate.
- `bpf_object__close()` closes `obj->token_fd` only when `> 0`; if a token FD can validly be `0`, it would not be closed. This may be intentional because `0` is treated as "not set" elsewhere, but it is a visible convention.
- `bpf_program__set_log_buf()` checks `prog->log_size > UINT_MAX` instead of the incoming `log_size`, which looks suspicious in isolation. Cross-chunk context may explain whether this is a bug or pre-existing ABI behavior.
- `map_btf_datasec_resize()` mutates object BTF by adding a new array type and rewriting datasec/var metadata. If resizing BTF fails after resizing mmap, `bpf_map__set_value_size()` clears BTF IDs, which preserves map use but loses type metadata.
- `parse_cpu_mask_str()` reallocates the mask to `end + 1` bytes and then `memset(tmp + *mask_sz, 0, start - *mask_sz)`. It assumes ranges arrive in ascending/non-overlapping order; a later range with `start < *mask_sz` can underflow the size argument. Sysfs CPU masks are normally sorted, but the public parser accepts arbitrary strings.
- Legacy probe creation mutates tracefs and relies on later cleanup. Failures between event creation and link ownership transfer are handled, but process crashes can leave tracefs probe entries.
- Single kprobe/uprobe attach mode falls back to legacy based on PMU type discovery. Missing sysfs files, tracefs permissions, or nonstandard mount layout directly alter behavior.
- Multi-kprobe pattern attach can use either `available_filter_functions_addrs` or `available_filter_functions` plus kallsyms; mismatches between these files and kernel symbol handling are partly compensated for `.llvm.` suffixes but remain environment-sensitive.
- `bpf_map__attach_struct_ops()` returns `libbpf_err_ptr(fd)` when `bpf_link_create()` fails, but `fd` is the raw negative return from wrapper/syscall path rather than explicitly `-errno` in this chunk. The expected convention depends on `bpf_link_create()` implementation outside this chunk.
- Perf buffer record reading trusts `ehdr->size` from the mapped ring. Corrupt or malicious producer data could cause abnormal pointer arithmetic; in normal kernel-produced perf rings this is controlled by the kernel.
- Perf buffer APIs expose raw mmap pointer via `perf_buffer__buffer()` with `buf_size = pb->mmap_size`, excluding the metadata page even though the returned base is the start of the full mapping. Consumers need API-specific expectations from headers/docs.
- `bpf_object__open_skeleton()` returns on populate failure without closing the partially opened object. The generated skeleton destroy path can clean it if called, but direct error handling by callers must be correct.
- `bpf_object__open_subskeleton()` sets variable addresses when found but does not explicitly error if a named variable is absent in the datasec; missing variables may leave caller-provided addresses unchanged.
- Skeleton attach handles old `bpf_map_skeleton` layouts through size checks. Incorrect size fields from generated code can lead to skipped map auto-attach or unsafe pointer arithmetic.

## Unresolved Cross-Chunk References

- Object/program/map structure definitions and most field invariants are outside this chunk, including exact meanings of `OBJ_PREPARED`, `OBJ_LOADED`, `LIBBPF_MAP_*`, `SEC_*`, and map creation state.
- The object load pipeline before this range determines when `sec_def` is assigned, when BTF IDs are loaded, when maps/programs are created, and how `libbpf_prepare_prog_load()` populates attach fields.
- `bpf_program__exit()`, `bpf_map__is_struct_ops()`, `bpf_object_unload()`, and map mmap helpers determine whether teardown and resizing are complete and safe.
- Kernel feature detection (`kernel_supports()` and `FEAT_*` flags) is defined outside this chunk and controls perf link, syscall wrapper, BTF func info, and other paths.
- BTF/module loading helpers (`bpf_object__load_vmlinux_btf()`, `load_module_btfs()`, `btf_load_from_kernel()`) are external to this range but central to tracing/freplace attach resolution.
- ELF symbol and archive helpers for uprobe resolution are declared elsewhere; this chunk only shows their use.
- USDT manager internals are not visible here, so cookie handling, multi-probe expansion, and link cleanup details are cross-chunk.
- Name arrays used by `libbpf_bpf_*_type_str()` are external.
- The public headers define option struct layouts and documented semantics for `bpf_*_opts`; this chunk relies on `OPTS_GET()` defaults but does not show ABI declarations.
