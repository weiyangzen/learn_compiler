## `sources/bpftool/src/cgroup.c`
- Purpose: implements `bpftool cgroup` subcommands for listing, tree-walking, attaching, and detaching BPF programs on cgroup hooks. It is the CLI layer over `bpf_prog_query[_opts]()`, `bpf_prog_attach()`, and `bpf_prog_detach2()`.
- Important symbols/config: `cgroup_attach_types[]` is the canonical attach-type scan set; `query_flags` switches between attached vs effective views via `BPF_F_QUERY_EFFECTIVE`; `parse_attach_type()` accepts both libbpf’s current attach-type strings and older bpftool-compatible prefixes from `bpf_attach_type_input_str()`. Output is dual-mode through `json_output/json_wtr`.
- Dependencies/integration: uses helpers from `main.h` and `common.c` (`p_err`, `get_prog_full_name`, `bpf_attach_type_input_str`), libbpf BTF APIs to resolve `attach_btf_name`, and `nftw()` plus `/proc/mounts` parsing for `tree`.
- Risks/study notes: fixed arrays of 1024 IDs/flags in query paths mean no retry if a cgroup has more attached programs; `libbpf_find_kernel_btf()` result is stored globally and never freed; tree walk re-calls that lookup per visited cgroup; unsupported attach types are tolerated via `EINVAL`, so failures can be partly hidden by design.

## `sources/bpftool/src/common.c`
- Purpose: shared utility layer for the whole bpftool frontend: error/info printing, bpffs mounting/pinning, FD/object parsing, pinned-object table construction, map/prog lookup helpers, kernel-config reading, and small environment probes like RLIMIT handling.
- Important symbols/config: `p_err()` and `p_info()` centralize human vs JSON output; `known_to_need_rlimit()`/`set_max_rlimit()` implement bpftool’s own memlock-vs-memcg probe; `open_obj_pinned[_any]()`, `prog_parse_fd[s]()`, `map_parse_fd[s]()` are the main object-resolution entry points used by multiple commands.
- Dependencies/integration: relies heavily on libbpf object/query APIs, `/proc/self/fd*`, `/proc/mounts`, sysfs netdev metadata, zlib for compressed kernel config, and the global flags exported by `main.c` (`json_output`, `block_mount`, etc.).
- Risks/study notes: `do_build_table_cb()` always calls `bpf_prog_get_info_by_fd()` and reads a `bpf_prog_info` ID even after filtering for arbitrary `build_fn_type`, so pinned-path indexing looks correct only for program objects and is suspicious for links/maps; `get_fd_type()` infers type by `readlink()` string matching, which is pragmatic but not ABI-strong; `read_kernel_config()` hard-checks the auto-generated header format and skips silently on distro variations.

## `sources/bpftool/src/feature.c`
- Purpose: implements `bpftool feature probe` and `list_builtins`, combining kernel config parsing, procfs/sysctl inspection, and live libbpf-based capability probes for program types, map types, helpers, and selected ISA/verifier features.
- Important symbols/config: `probe_component` selects kernel-wide vs device-offload probing; `full_mode` controls noisy helper tests; `define_prefix` switches output into C macro generation mode; `handle_perms()` enforces privilege requirements, optionally dropping caps for explicit `unprivileged` runs.
- Dependencies/integration: uses `read_kernel_config()` from `common.c`, libbpf probe helpers (`libbpf_probe_bpf_prog_type`, `...map_type`, `...helper`), direct `bpf_prog_load()`/`bpf_map_create()` for special cases, and optional libcap when compiled with `USE_LIBCAP`.
- Risks/study notes: `supported_types[128]` assumes enum space stays within 128 entries; JSON numeric rendering in `print_kernel_option()` appears wrong because parsed values are newline-trimmed earlier but the integer path checks `*endptr == '\n'`; probe results are environment-sensitive and can fail due to privilege or device-firmware behavior rather than pure kernel feature absence.

## `sources/bpftool/src/gen.c`
- Purpose: implements `bpftool gen` for three distinct codegen/tooling paths: ELF linking (`object`), skeleton/subskeleton header generation from BPF ELF+BTF, and minimized CO-RE target BTF generation (`min_core_btf`).
- Important symbols/config: `get_map_ident()`, `get_datasec_ident()`, and the BTF-walking helpers shape generated C identifiers; `use_loader` flips between classic `bpf_object_skeleton` output and loader-program output; the `btfgen_*` family marks only relocation-relevant BTF types/members and then reconstructs a reduced BTF file.
- Dependencies/integration: depends on deep libbpf internals (`bpf_object__gen_loader`, `bpf_load_and_run`, `skip_mods_and_typedefs`, `bpf_core_calc_relo_insn`, linker APIs), BTF dump APIs for type emission, and globals from `main.c` such as `sign_progs`, `verifier_logs`, and key/cert paths.
- Risks/study notes: codegen is string-template-heavy and brittle by construction; one visible bug is `printf("t\tint %s_fd;\n", ident);` in the loader+struct_ops link generation path, which would emit malformed code; generated memory layout for datasecs intentionally assumes max 32-bit alignment to stay conservative across targets; loader mode actually loads the object during generation, so generation is not a pure offline transform.

## `sources/bpftool/src/iter.c`
- Purpose: implements `bpftool iter pin`, loading an iterator object, attaching its first program as an iterator link, and pinning that link into bpffs.
- Important symbols/config: `do_pin()` accepts `OBJ PATH [map MAP]`; optional `map` populates `bpf_iter_attach_opts.link_info` for map-targeted iterators; it always uses the first program returned by `bpf_object__next_program(obj, NULL)`.
- Dependencies/integration: reuses `map_parse_fd()` and `mount_bpffs_for_file()` from the shared utility layer and relies on libbpf object lifecycle plus `bpf_program__attach_iter()`/`bpf_link__pin()`.
- Risks/study notes: there is no validation that the object has exactly one iterator program or that the first program is the intended one; only `map`-specific link info is supported here, so other iterator target parameterizations visible elsewhere in bpftool are not surfaced by this command.

## `sources/bpftool/src/jit_disasm.c`
- Purpose: JIT image disassembly backend abstraction for bpftool, printing machine code emitted by BPF JITs using either LLVM’s disassembler C API or libbfd, with optional JSON tokenization and optional line-info annotation.
- Important symbols/config: compile-time split on `HAVE_LLVM_SUPPORT` vs `HAVE_LIBBFD_SUPPORT`; `disasm_print_insn()` is the public entry point and wraps backend init, per-instruction decode, line-info lookup, and opcode dumping.
- Dependencies/integration: consumes BTF/`bpf_prog_linfo` for source-line display, uses the shared `json_writer`, and in the libbfd path depends on symbol/address printing compatibility glue from `tools/dis-asm-compat.h`.
- Risks/study notes: the LLVM path’s `destroy_context()` calls `LLVMDisposeMessage(*ctx)` even though `ctx` is a disassembler context, which looks like the wrong destructor; JSON operand splitting is heuristic (`strtok` over spaces/comma/parens) and may mis-shape complex instruction syntaxes; backend availability is compile-time, not runtime.

## `sources/bpftool/src/json_writer.c`
- Purpose: minimal streaming JSON writer with stateful comma/indent handling, used pervasively by bpftool’s JSON output mode.
- Important symbols/config: `struct json_writer` tracks `FILE *out`, nesting depth, pretty-print flag, and pending separator; `jsonw_begin/end`, `jsonw_name`, and the typed emitters build all object/array/value output incrementally.
- Dependencies/integration: standalone except for standard libc; all bpftool commands rely on its formatting guarantees through the global `json_wtr`.
- Risks/study notes: `jsonw_vprintf_enquote()` wraps formatted text in quotes without escaping embedded JSON-special characters, so callers must ensure content is safe; `jsonw_puts()` only handles basic C escapes and does not encode arbitrary control bytes or Unicode escapes; the header advertises some float APIs that are compiled out here under `#ifdef notused`.

## `sources/bpftool/src/json_writer.h`
- Purpose: public interface for the streaming JSON writer used across bpftool.
- Important symbols/config: defines opaque `json_writer_t`, typed emitters for scalars and field pairs, and collection helpers for objects/arrays; uses `__printf` annotations from `<linux/compiler.h>` for format checking.
- Dependencies/integration: included from `main.h`, so it becomes part of the common interface seen by most command modules.
- Risks/study notes: API surface is slightly ahead of implementation in this subset (`jsonw_float`, `jsonw_float_field` are declared but not built in `json_writer.c`); there is no explicit error-reporting channel for I/O failures.

## `sources/bpftool/src/kernel/bpf/disasm.c`
- Purpose: textual disassembler for eBPF bytecode itself, separate from native JIT disassembly. It converts `struct bpf_insn` sequences into human-readable pseudo-assembly.
- Important symbols/config: lookup tables (`func_id_str`, `bpf_class_string`, `bpf_alu_string`, `bpf_jmp_string`, etc.) define the textual vocabulary; `print_bpf_insn()` is the main formatter and handles many kernel-internal encodings like signed div/mod markers, `movsx`, `BPF_ADDR_SPACE_CAST`, per-CPU address moves, atomics, and pseudo-calls.
- Dependencies/integration: paired with `disasm.h`; uses optional callbacks in `struct bpf_insn_cbs` to resolve call names and immediates from higher-level context; depends directly on Linux BPF opcode macros/types.
- Risks/study notes: several paths assume caller guarantees around instruction pairing, especially `ldimm64`; textual tables must stay synchronized with evolving opcode/helper spaces; this file knowingly formats non-UAPI/internal encodings, so it is tightly coupled to kernel-side semantics rather than stable user ABI alone.

## `sources/bpftool/src/kernel/bpf/disasm.h`
- Purpose: header for the internal eBPF instruction disassembler.
- Important symbols/config: exports string tables, `func_id_name()`, callback typedefs, `struct bpf_insn_cbs`, and `print_bpf_insn()`. The callback design lets callers inject address/name/imm resolution without modifying core formatting logic.
- Dependencies/integration: usable both inside and outside kernel builds via `#ifndef __KERNEL__` guards around libc includes; included by user-space bpftool code in this subset.
- Risks/study notes: the interface is intentionally low-level and callback-driven, so correct output quality depends on callers wiring `cb_call`/`cb_imm` consistently; exported tables expose internal formatting choices as de facto shared state.

## `sources/bpftool/src/link.c`
- Purpose: implements `bpftool link` show/list/pin/detach, including rich formatting for many link subtypes such as tracing, cgroup, iter, netfilter, tcx/netkit, kprobe/uprobe multi, perf-event, and struct_ops.
- Important symbols/config: `link_parse_fd()` resolves links by `id` or pinned path; `do_show_link()` performs the multi-stage `bpf_link_get_info_by_fd()` dance, allocating subtype-specific buffers when the kernel reports variable-length payloads; JSON/plain emitters are split by subtype.
- Dependencies/integration: uses shared object tables (`build_pinned_obj_table`, refs table emission), kernel symbol loading via `dump_data dd`, and helper renderers from `main.h`/`json_writer.h`. It also reads kernel config via `read_kernel_config()` to account for x86 IBT when matching kprobe addresses.
- Risks/study notes: `show_kprobe_multi_json()` and `show_kprobe_multi_plain()` increment `j` with `if (j++ == info->kprobe_multi.count)` after indexing `data[j]`, which can advance to out-of-bounds before loop exit; pinned-path reporting inherits the `build_pinned_obj_table()` concern from `common.c`; display logic is subtype-heavy and easy to desynchronize from kernel `bpf_link_info` layout changes.

## `sources/bpftool/src/main.c`
- Purpose: top-level CLI entrypoint: global option parsing, command dispatch, JSON writer lifecycle, version reporting, and batch-file execution.
- Important symbols/config: global flags (`json_output`, `show_pinned`, `block_mount`, `verifier_logs`, `use_loader`, `sign_progs`, etc.) become shared process state for all subcommands; `commands[]` is the top-level object dispatcher; `do_batch()` implements a simple shell-like batch parser with continuation support.
- Dependencies/integration: depends on every command module through `main.h`; wires libbpf debug output via `libbpf_set_print(print_all_levels)`; owns `base_btf` lifetime and signing key/cert argument validation.
- Risks/study notes: batch parsing is intentionally simple and not shell-compatible, so quoting/escaping/comments are lossy (`#` comments are stripped before quote awareness, no escape syntax); global mutable state makes command behavior process-wide and order-sensitive; bootstrap mode is inferred from missing function pointers in `commands[]`.

## `sources/bpftool/src/main.h`
- Purpose: central shared header for bpftool command modules, exporting globals, argument-parsing macros, helper declarations, shared enums, and feature-conditional stubs.
- Important symbols/config: `NEXT_ARG`, `REQ_ARGS`, `GET_ARG`, and related macros are the dominant CLI parsing idiom; `enum bpf_obj_type` is bpftool-local and used for pinned/ref tables; weak declarations allow bootstrap builds where only a subset of commands is present.
- Dependencies/integration: pulls in libbpf, kernel BPF headers, `bpf/skel_internal.h`, `json_writer.h`, and exposes almost all cross-module helper contracts seen in this subset.
- Risks/study notes: the argument macros are concise but side-effect-heavy and can obscure control flow; `#pragma GCC poison u8/u16/...` is a deliberate safeguard against kernel-only typedef leakage into userspace code; the header mixes frontend concerns, low-level BTF/disasm interfaces, and signing hooks, so it is the main coupling point in this directory.
