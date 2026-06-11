## `sources/libbpf/src/libbpf.c`

**Purpose:**  
This chunk is the core of libbpf’s ELF object loader: it opens eBPF ELF objects, parses sections/symbols/BTF/BTF.ext, discovers programs and maps, collects relocations, resolves externs, prepares maps/programs, applies CO-RE and subprogram relocations, loads BTF/maps/programs into the kernel, and supports pinning/unpinning.

**Important Symbols And Configuration:**  
- Public entry points visible here include `bpf_object__open_file`, `bpf_object__open`, `bpf_object__open_mem`, `bpf_object__prepare`, `bpf_object__load`, map/program pin APIs, map reuse/autocreate APIs, version/print APIs.
- Central state structs: `struct bpf_object`, `struct bpf_program`, `struct bpf_map`, `struct elf_state`, `struct reloc_desc`, `struct extern_desc`, `struct module_btf`, `struct bpf_struct_ops`.
- Section constants drive interpretation: `.data`, `.bss`, `.rodata`, `.kconfig`, `.ksyms`, `.struct_ops`, `.struct_ops.link`, `.addr_space.1`.
- Relocation types include map loads, data references, extern loads/calls, subprogram calls/addresses, CO-RE, and instruction-array jump tables.
- Name tables map kernel enum values to strings for attach types, link types, map types, and program types.
- Runtime knobs include `LIBBPF_LOG_LEVEL`, `LIBBPF_BPF_TOKEN_PATH`, `bpf_object_open_opts`, custom BTF path, kconfig string, kernel log buffers, and token path.

**Dependencies:**  
Uses Linux UAPI headers, BPF syscalls/helpers from `bpf.h`, BTF handling from `btf.h`, libelf/GElf for ELF parsing, zlib for `/boot/config-*` and `/proc/config.gz`, procfs files such as `/proc/kallsyms` and `/proc/<pid>/fdinfo`, bpffs at `/sys/fs/bpf`, and internal utilities from `libbpf_internal.h`, `hashmap.h`, `bpf_gen_internal.h`, and `zip.h`.

**Integration Role:**  
The load path is staged: `bpf_object_open()` initializes ELF, collects sections/programs/BTF/externs/maps/relocations, then `bpf_object_prepare()` resolves token/BTF/externs, sanitizes maps, initializes struct_ops, relocates code/data/CO-RE, loads BTF, creates maps, and sanitizes programs. `bpf_object_load()` then loads entry programs, initializes prog arrays, prepares struct_ops map values, and cleans temporary BTF/module state.

**Notable Mechanics:**  
- Map FDs are preallocated with placeholder memfds so relocations can reference stable FD numbers before actual kernel map creation.
- BTF is patched for DATASEC sizes/offsets and sanitized for older kernels lacking newer BTF features.
- CO-RE relocation searches vmlinux BTF first, then module BTFs unless a custom BTF override is used.
- Subprogram code is appended per main program, so call offsets are recalculated independently for each entry program.
- Externs support `.kconfig` values, kallsyms-based ksyms, typed ksyms/kfuncs via BTF, weak unresolved defaults, and virtual `LINUX_*` values.
- Internal global data maps can be mmap-backed and later remapped onto kernel map memory.
- Verifier logs are post-processed to replace poisoned relocation errors with clearer map, kfunc, or CO-RE diagnostics.

**Risks And Edge Cases:**  
- Many paths depend on kernel feature probing; behavior changes across kernel versions.
- FD placeholder reuse is delicate: breaking `reuse_fd()` assumptions would corrupt relocation/load behavior.
- BTF mutation can invalidate type/string pointers, and some functions explicitly refetch after edits.
- CO-RE and struct_ops depend heavily on BTF consistency; missing or incompatible types return hard errors.
- Pinning requires bpffs and sanitizes generated path names differently for object-level pinning.
- Kconfig parsing accepts compressed or plain config files but treats unresolved strong externs as fatal.
- Cross-endian objects are converted for introspection but rejected for actual kernel loading unless generating a loader.
- The chunk ends mid-file at `bpf_map__destroy`, so destruction/close logic is only partially visible.

**Study Notes:**  
Start with `bpf_object_open()`, `bpf_object_prepare()`, and `bpf_object_load()` to understand the lifecycle. Then trace maps through `bpf_object__init_maps()` and `bpf_object__create_maps()`, programs through `bpf_object__add_programs()` and `bpf_object__load_progs()`, and relocations through `bpf_object__collect_relos()` plus `bpf_object__relocate()`. For ABI/tooling relevance, focus on ELF section handling, BTF/BTF.ext parsing, relocation descriptors, placeholder FD reuse, and kernel feature-dependent fallbacks.
