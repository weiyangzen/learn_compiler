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
