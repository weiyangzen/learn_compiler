# Research: sources/bpf-next/tools/lib/bpf/libbpf.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/lib/bpf/libbpf.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/lib/bpf/libbpf.c/chunk-c51adb539da8-00001-of-00002_research.md` |
| 2 | 262144-407003 | `Docs/researches/chunks/sources/bpf-next/tools/lib/bpf/libbpf.c/chunk-c51adb539da8-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-c51adb539da8-00001-of-00002`

## `sources/bpf-next/tools/lib/bpf/libbpf.c`

Partial view of libbpf’s central ELF/BPF object loader implementation. This chunk covers object opening, ELF scanning, BTF/BTF.ext handling, map/program discovery, relocation collection and application, extern resolution, map creation/reuse/pinning, BPF token setup, and program loading.

Purpose: provide the core state machine for loading an eBPF ELF object into the kernel. The main lifecycle visible here is `bpf_object__open_file()` / `bpf_object__open_mem()` -> `bpf_object_open()` -> ELF/BTF/map/program/relo collection -> `bpf_object__prepare()` / `bpf_object__load()` -> map creation, relocation, BTF upload, program load, optional pinning.

Important symbols and structures:
- `struct bpf_object`: top-level object state, including ELF state, BTF, programs, maps, externs, kernel feature cache, token FD, arena/jumptable data, and load state.
- `struct bpf_program`: per-program metadata, section offsets, instructions, relocations, BTF func/line info, attach metadata, verifier log settings, autoload/autoattach flags.
- `struct bpf_map`: map definition, BTF IDs, pinning/reuse state, mmap backing, struct_ops state, inner-map/init-slot support.
- `struct reloc_desc`: normalized relocation representation for map loads, calls, externs, CO-RE, subprog addresses, data, and instruction-array jump tables.
- `struct extern_desc`: models `.kconfig` and `.ksyms` externs, including weak/strong resolution, Kconfig layout, kernel BTF IDs, and kfunc/module BTF linkage.
- Name tables `attach_type_name`, `link_type_name`, `map_type_name`, `prog_type_name` provide enum-to-string mappings for diagnostics/API helpers.

Key loading stages visible:
- ELF validation in `bpf_object__elf_init()` requires 64-bit relocatable ELF and either `EM_BPF` or old `EM_NONE`.
- `bpf_object__elf_collect()` scans sections, extracts license/version, BTF/BTF.ext, executable program sections, `.maps`, `.data*`, `.rodata*`, `.bss*`, `.struct_ops`, arena data, jump tables, and relocation sections.
- `bpf_object__add_programs()` discovers `STT_FUNC` symbols in executable sections and creates `bpf_program` records.
- `bpf_object__init_maps()` initializes BTF-defined maps, global-data internal maps, `.kconfig` maps, and struct_ops maps.
- `bpf_object__collect_relos()` routes relocation sections to program, `.maps`, or struct_ops relocation collection.
- `bpf_object_prepare()` performs token setup, trivial load probe, vmlinux BTF load, extern resolution, map sanitization, struct_ops kernel layout init, relocation, BTF upload, map creation, and program preparation.
- `bpf_object_load()` then loads entry-point programs, initializes prog-array slots, prepares struct_ops values, finalizes gen-loader output if used, and marks the object loaded.

Dependencies:
- libelf/GELF for ELF parsing.
- zlib for reading compressed kernel config.
- Linux UAPI headers for BPF, BTF, perf, ring buffer, and syscall constants.
- Internal libbpf modules: `btf.h`, `bpf.h`, `libbpf_internal.h`, `hashmap.h`, `bpf_gen_internal.h`, `zip.h`.
- Kernel runtime interfaces: `bpf()` wrappers, `/proc/kallsyms`, `/proc/config.gz`, `/boot/config-*`, bpffs, BTF object iteration, map/prog load syscalls, memfd placeholders.

Integration role:
- This file is the loader’s hub. It coordinates lower-level syscall wrappers, BTF manipulation, CO-RE relocation logic, feature probing, map/program APIs, and public libbpf object APIs.
- It bridges compile-time ELF/BTF metadata to runtime kernel objects: maps get placeholder FDs first, relocations are applied against stable FD numbers, then placeholders are reused for real map FDs.
- It also adapts to kernel feature availability through `kernel_supports()` and BTF sanitization/fallback paths.

Notable behavior:
- `LIBBPF_LOG_LEVEL` controls default logging verbosity; users can replace the print callback with `libbpf_set_print()`.
- `SEC("?name")` convention disables autoload/autocreate by default for programs and struct_ops maps.
- Internal global data maps use array maps, optionally `BPF_F_MMAPABLE`, and `.rodata` / `.kconfig` are frozen after initialization.
- Ring buffer `max_entries` is rounded up to a power-of-two multiple of page size.
- Older kernels are handled through sanitization: unsupported BTF kinds/features are rewritten or suppressed before BTF load.
- CO-RE relocations are resolved against vmlinux BTF, optional custom BTF, and then module BTFs if needed.
- Weak unresolved kfunc/map/CO-RE cases can be “poisoned” into recognizable verifier failures, then verifier logs are patched into clearer diagnostics.
- `BPF_MAP_TYPE_ARENA`, `.addr_space.1`, `.jumptables`, `BPF_MAP_TYPE_INSN_ARRAY`, and BPF token support are present in this chunk.

Risks and sharp edges:
- Many paths depend on exact ELF/BTF shape; corrupted offsets, missing BTF, stripped symbols, bad section sizes, unsupported static programs outside `.text`, or invalid relocation targets fail load early.
- Placeholder FD reuse is subtle: relocation correctness depends on stable FD numbers and careful `reuse_fd()` behavior.
- BTF mutation invalidates pointers; functions like `clone_func_btf_info()` explicitly refetch BTF pointers after append operations.
- Kernel feature fallbacks can change load semantics, especially BTF sanitization, global data map autocreation, helper rewrites, and optional BTF upload.
- Extern resolution reads host kernel state; weak externs may silently default to zero, while strong unresolved externs fail.
- Pinning requires bpffs and path validation; auto-pin rollback attempts to unpin prior maps/programs on failure.
- Some error handling returns raw negative errno, while public wrappers use `libbpf_err()` / `libbpf_err_ptr()`, so callers must observe libbpf’s error conventions.

Study notes:
- Start with `bpf_object_open()`, `bpf_object_prepare()`, and `bpf_object_load()` to understand the loader state machine.
- Then follow `bpf_object__elf_collect()` for how ELF sections become programs/maps/relocations.
- For relocation logic, read `bpf_program__record_reloc()`, `bpf_object__relocate_calls()`, `bpf_object__relocate_data()`, and `bpf_object__relocate_core()` together.
- For map semantics, focus on `parse_btf_map_def()`, `bpf_object__init_user_btf_map()`, `bpf_object__create_map()`, and `bpf_object__create_maps()`.
- For ABI-sensitive behavior, pay attention to BPF instruction offsets, `BPF_INSN_SZ`, endian conversion, BTF type IDs, BTF.ext func/line record rewriting, and verifier log patching.

### Chunk 2: `chunk-c51adb539da8-00002-of-00002`

## `sources/bpf-next/tools/lib/bpf/libbpf.c`

This chunk covers libbpf’s public and internal runtime APIs for object cleanup, program/map metadata mutation, SEC() section dispatch, BTF attach target resolution, link creation/destruction, probe attachment, perf buffers, CPU mask parsing, and skeleton population/attachment.

**Purpose**

The code is core libbpf glue between parsed BPF ELF objects and kernel BPF syscalls. It manages object lifetime, exposes `bpf_object`, `bpf_program`, `bpf_map`, and `bpf_link` accessors/mutators, maps ELF section names to BPF program/attach types, resolves BTF IDs for tracing-style programs, attaches programs to kernel/user hooks, and wires generated BPF skeletons to loaded objects.

**Important Symbols And Configuration**

- Object/map/program lifecycle:
  - `bpf_object__close()`, `bpf_map__destroy()`
  - `bpf_object__next_program()`, `bpf_object__prev_program()`
  - `bpf_object__next_map()`, `bpf_object__prev_map()`
  - `bpf_object__find_map_by_name()`
- Program configuration:
  - `bpf_program__set_autoload()`, `bpf_program__set_autoattach()`
  - `bpf_program__set_type()`, `bpf_program__set_expected_attach_type()`
  - `bpf_program__set_flags()`, `bpf_program__set_log_buf()`
  - `bpf_program__set_insns()`
  - `bpf_program__clone()`
- Map configuration:
  - `bpf_map__set_type()`, `bpf_map__set_key_size()`, `bpf_map__set_value_size()`
  - `bpf_map__set_initial_value()`, `bpf_map__initial_value()`
  - `bpf_map__set_inner_map_fd()`
  - `bpf_map__set_exclusive_program()`
- SEC() dispatch:
  - `section_defs[]`
  - `SEC_DEF(...)`
  - `libbpf_register_prog_handler()`
  - `libbpf_unregister_prog_handler()`
  - `find_sec_def()`, `sec_def_matches()`
  - `libbpf_prog_type_by_name()`
  - `libbpf_attach_type_by_name()`
- BTF attach target resolution:
  - `btf_get_kernel_prefix_kind()`
  - `libbpf_find_vmlinux_btf_id()`
  - `libbpf_find_attach_btf_id()`
  - `bpf_program__set_attach_target()`
- Link APIs:
  - `bpf_link__open()`, `bpf_link__pin()`, `bpf_link__unpin()`
  - `bpf_link__destroy()`, `bpf_link__disconnect()`
  - `bpf_link__update_program()`, `bpf_link__update_map()`
- Attach APIs:
  - `bpf_program__attach_perf_event_opts()`
  - `bpf_program__attach_kprobe_opts()`
  - `bpf_program__attach_ksyscall()`
  - `bpf_program__attach_kprobe_multi_opts()`
  - `bpf_program__attach_uprobe_opts()`
  - `bpf_program__attach_uprobe_multi()`
  - `bpf_program__attach_usdt()`
  - `bpf_program__attach_tracepoint_opts()`
  - `bpf_program__attach_raw_tracepoint_opts()`
  - `bpf_program__attach_trace()`, `bpf_program__attach_lsm()`
  - `bpf_program__attach_cgroup()`, `bpf_program__attach_tcx()`, `bpf_program__attach_netkit()`, `bpf_program__attach_netfilter()`
  - `bpf_program__attach()`
- Perf buffer support:
  - `perf_buffer__new()`, `perf_buffer__new_raw()`
  - `perf_buffer__poll()`, `perf_buffer__consume()`
  - `perf_buffer__free()`
- Skeleton support:
  - `bpf_object__open_skeleton()`
  - `bpf_object__open_subskeleton()`
  - `bpf_object__load_skeleton()`
  - `bpf_object__attach_skeleton()`
  - `bpf_object__detach_skeleton()`
  - `bpf_object__destroy_skeleton()`

**Dependencies**

This code depends heavily on Linux kernel BPF, perf, tracefs/debugfs, BTF, ELF, and syscall interfaces:

- Kernel BPF syscalls/wrappers: `bpf_prog_load`, `bpf_link_create`, `bpf_link_update`, `bpf_obj_get`, `bpf_obj_pin`, map operations, `bpf_prog_get_info_by_fd`.
- Perf events: `perf_event_open`, `PERF_EVENT_IOC_SET_BPF`, `PERF_EVENT_IOC_ENABLE`, `PERF_EVENT_IOC_DISABLE`.
- Filesystem probes:
  - `/sys/bus/event_source/devices/kprobe/...`
  - `/sys/bus/event_source/devices/uprobe/...`
  - `/sys/kernel/tracing`
  - `/sys/kernel/debug/tracing`
  - `/sys/devices/system/cpu/online`
  - `/sys/devices/system/cpu/possible`
- ELF/BTF helpers visible by call only: `elf_find_func_offset*`, `elf_resolve_*`, `btf__*`, `btf_load_from_kernel`, `load_module_btfs`.
- Libbpf internal utilities/macros: `OPTS_VALID`, `OPTS_GET`, `LIBBPF_OPTS`, `DECLARE_LIBBPF_OPTS`, `ERR_PTR`, `PTR_ERR`, `IS_ERR`, `libbpf_err`, `libbpf_err_ptr`, `zfree`, `zclose`, `kernel_supports`.

**Integration Role**

`section_defs[]` is the main integration table connecting ELF `SEC()` names to program types, attach types, flags, and auto-attach handlers. It supports many BPF attachment families: kprobes, uprobes, USDT, tracepoints, raw tracepoints, BTF tracing, LSM, iterators, XDP, cgroup hooks, sockmap/sk_msg, struct_ops, tcx, netkit, and netfilter.

The skeleton functions integrate generated bpftool skeleton structs with runtime `bpf_object` instances. They populate map/program pointers by name, load the object, expose mmap-backed data areas, and auto-attach programs or `struct_ops` maps where supported.

The attach APIs abstract multiple kernel capability paths. For example, kprobe/uprobe attachment can use modern perf PMU interfaces, BPF links, or legacy tracefs event creation depending on options and kernel support.

**Risks And Edge Cases**

- Many mutators reject changes after creation/load using `OBJ_LOADED`, `OBJ_PREPARED`, or `map_is_created()`. Call order is critical.
- Custom SEC handler registration is global static state; handler IDs can exhaust at `INT_MAX`, fallback handler registration is exclusive, and unregister shifts the array.
- Legacy kprobe/uprobe attachment writes into tracefs event files and must clean up on failure. Partial failure cleanup paths are important.
- `parse_cpu_mask_str()` reallocates a `bool` mask by byte count; correctness depends on `sizeof(bool) == 1`, which is true for C `_Bool` on common ABIs but still worth noticing.
- `bpf_program__set_log_buf()` checks `prog->log_size > UINT_MAX` instead of the incoming `log_size`; this may be intentional or a subtle validation issue visible in this chunk.
- `bpf_map__initial_value()` writes `*psize` without a null check for non-`struct_ops` maps, unlike the `struct_ops` branch.
- `bpf_map__attach_struct_ops()` returns `libbpf_err_ptr(-EINVAL)` on allocation failure instead of `-ENOMEM`.
- `bpf_link_create()` error returns are sometimes passed through directly as `fd` values and sometimes normalized from `errno`; callers need consistent `libbpf_get_error()` handling.
- Auto-attach functions can return success with `*link == NULL` for bare sections like `SEC("kprobe")` or `SEC("uprobe")`; explicit `bpf_program__attach()` treats that as unsupported.
- Probe section parsing uses GNU `%m` `sscanf` allocation, so portability depends on libc support.
- Perf buffer setup updates the BPF map after opening/enabling each perf event; error cleanup deletes map entries through `perf_buffer__free()`.

**Study Notes**

Read this chunk as libbpf’s runtime contract layer. The dominant pattern is: validate option struct size, validate object/load state, derive kernel syscall attributes from object/program defaults plus user overrides, call a kernel-facing helper, then return negative errno through libbpf’s error-pointer conventions.

For compiler or ABI study, important areas are the ELF section naming ABI (`section_defs[]`), BTF type-ID resolution for tracing/LSM/iterator/freplace programs, and skeleton struct layout compatibility checks such as `map_skel_sz < offsetofend(...)`.

For debugging attach failures, follow the path from `bpf_program__attach()` to the section’s `prog_attach_fn`, then into the specific attach API. Most warnings include program name, target name, and normalized errno text, which is the primary diagnostic surface.
