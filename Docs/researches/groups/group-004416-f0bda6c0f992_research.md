## `sources/bpf-next/tools/bpf/bpftool/gen.c`
- Purpose: implements `bpftool gen` subcommands for BPF object linking (`object`), skeleton/subskeleton header generation, and minimized CO-RE target BTF generation (`min_core_btf`).
- Important symbols: `do_skeleton()`, `do_subskeleton()`, `do_object()`, `do_min_core_btf()`, `gen_trace()`, `codegen_*()` helpers, `gen_st_ops_shadow*()` for `struct_ops` shadow views, and the `btfgen_*()` family for relocation-driven BTF minimization.
- Key configuration/behavior: respects global flags from `main.c`/`main.h` such as `use_loader`, `sign_progs`, `verifier_logs`, `private_key_path`, and `cert_path`; loader mode emits self-loading skeletons with embedded loader bytecode and optional signatures.
- Dependencies: heavy on libbpf/BTF APIs (`bpf_object__*`, `btf__*`, `bpf_core_*`, `bpf_linker__*`), `json_writer.h` only indirectly via shared CLI infrastructure, and `skel_internal.h` concepts from `main.h`.
- Integration role: this is the codegen bridge between compiled `.o` BPF ELF artifacts and generated C headers/runtime loaders used by user space; it also produces reduced BTF blobs for CO-RE deployment.
- Risks: large amount of emitted C is built through `printf`/template strings, so formatting bugs are easy to introduce; memory layout logic for mmapable data sections intentionally assumes 32-bit alignment and needs careful validation; visible `printf("t\tint %s_fd;\n", ident);` in the struct_ops loader-link branch looks like a literal typo; BTF minimization only handles selected BTF kinds and returns errors for unsupported kinds.
- Study notes: trace the two skeleton paths separately (`use_loader` vs normal libbpf skeleton); the `btfgen_record_*` functions encode the relocation-to-minimal-BTF policy and are the highest-value area for understanding CO-RE output semantics.

## `sources/bpf-next/tools/bpf/bpftool/iter.c`
- Purpose: implements `bpftool iter pin`, which loads a BPF iterator program, optionally binds iterator link info to a map target, attaches it, and pins the resulting link in bpffs.
- Important symbols: `do_pin()`, `do_help()`, `do_iter()`.
- Dependencies: libbpf object/program/link APIs, `bpf_iter_attach_opts`, shared helpers from `main.h` such as `map_parse_fd()`, `mount_bpffs_for_file()`, `cmd_select()`, and CLI argument macros.
- Integration role: thin command wrapper for iterator attachment, complementary to `link.c` pin/show flows.
- Risks: assumes the first program in the object is the iterator program (`bpf_object__next_program(obj, NULL)`); only parses the optional `map` attachment context; cleanup is manual but straightforward.
- Study notes: good example of bpftool’s common pattern: parse arguments, open/load object, attach first matching program, pin link, destroy transient handles.

## `sources/bpf-next/tools/bpf/bpftool/jit_disasm.c`
- Purpose: disassembles JITed native machine code for BPF programs, with either LLVM or libbfd backends selected at build time.
- Important symbols: backend-specific `init_context()`, `destroy_context()`, `disassemble_insn()`, plus shared `disasm_print_insn()` and `disasm_init()`.
- Configuration: compiled conditionally under `HAVE_LLVM_SUPPORT` and/or `HAVE_LIBBFD_SUPPORT`; JSON output is supported by tokenizing formatted disassembly into `"operation"` and `"operands"`.
- Dependencies: LLVM C disassembler APIs or GNU `bfd`/`dis-asm` APIs, plus BTF line info helpers from `main.h` (`btf_dump_linfo_*`).
- Integration role: backend utility used by bpftool program inspection flows to print JIT images with optional line info and opcode bytes.
- Risks: JSON formatting depends on backend string formatting/tokenization and is somewhat heuristic; LLVM cleanup pairing deserves scrutiny because `LLVMCreateDisasm*()` is paired here with `LLVMDisposeMessage(*ctx)` instead of a dedicated disassembler destroy call; libbfd backend depends on running executable path resolution via `/proc/self/exe`.
- Study notes: `disasm_print_insn()` is the stable cross-backend contract; backend sections mainly normalize output and symbol/address formatting.

## `sources/bpf-next/tools/bpf/bpftool/json_writer.c`
- Purpose: minimal streaming JSON emitter that manages commas, nesting, optional pretty-printing, and primitive/value helpers.
- Important symbols: opaque `struct json_writer`, `jsonw_new()`, `jsonw_destroy()`, `jsonw_name()`, `jsonw_start/end_object()`, `jsonw_start/end_array()`, and typed field/value helpers.
- Dependencies: standard I/O and formatting only; no external JSON library.
- Integration role: foundational output layer used across bpftool commands for `--json` and `--pretty`.
- Risks: string escaping is limited to common C escapes and explicitly does not emit Unicode escapes; `jsonw_destroy()`/`jsonw_reset()` assert `depth == 0`, so callers must close all structures correctly; `jsonw_vprintf_enquote()` does not escape formatted content beyond surrounding quotes.
- Study notes: separator management is centralized in `jsonw_eor()`; pretty formatting is newline+indent only and intentionally simple.

## `sources/bpf-next/tools/bpf/bpftool/json_writer.h`
- Purpose: public interface for the lightweight JSON writer used across bpftool.
- Important symbols: opaque `json_writer_t`, lifecycle APIs, primitive emitters, combined `*_field` helpers, collection open/close functions, and `jsonw_err_handler_fn` typedef.
- Dependencies: `linux/compiler.h` for `__printf` annotations and standard varargs/stdint/stdio headers.
- Integration role: shared contract for every command that emits JSON.
- Risks: header declares `jsonw_float()` and `jsonw_float_field()`, but the `.c` file compiles those only under `#ifdef notused`; that mismatch is harmless only if no translation unit references them in the current build.
- Study notes: the API is intentionally stateful and stream-oriented rather than building DOM-like objects.

## `sources/bpf-next/tools/bpf/bpftool/link.c`
- Purpose: implements `bpftool link` commands for showing/listing links, pinning them, and detaching them.
- Important symbols: `link_parse_fd()`, `do_show()`, `do_show_link()`, `show_link_close_json/plain()`, many per-link-type render helpers (`show_iter_*`, `show_kprobe_multi_*`, `show_perf_event_*`, `netfilter_dump_*`), and `do_detach()`.
- Dependencies: libbpf link/prog APIs, perf event constants, `hashmap` for pinned-path and PID-reference lookup, `json_writer`, `xlated_dumper.h` symbol helpers, and shared object-ref support from `pids.c`.
- Integration role: primary introspection surface for kernel `bpf_link` objects, enriching raw link info with pinned paths, owning PIDs, program type details, symbol names, and device names.
- Risks: `do_show_link()` uses a retry/reallocate pattern for variable-length kernel info fields and must keep the shape in sync with kernel `bpf_link_info`; `show_kprobe_multi_*()` relies on symbol ordering and CET/IBT heuristics; some helpers write through global `json_wtr` instead of the passed writer parameter.
- Study notes: link rendering is split cleanly by `info->type`; the global `link_table`/`refs_table` enrichment path is shared with `map.c`.

## `sources/bpf-next/tools/bpf/bpftool/main.c`
- Purpose: bpftool process entry point, global option parsing, command dispatch, batch execution, JSON lifecycle management, and version reporting.
- Important symbols: global flags (`json_output`, `pretty_output`, `show_pinned`, `verifier_logs`, `use_loader`, `sign_progs`, etc.), `cmd_select()`, `is_prefix()`, `detect_common_prefix()`, `make_args()`, `do_batch()`, `do_version()`, and `main()`.
- Configuration: parses `--json`, `--pretty`, `--bpffs`, `--mapcompat`, `--nomount`, `--debug`, `--use-loader`, `--sign`, `--base-btf`, plus signing certificate/key paths.
- Dependencies: libbpf version helpers, BTF parsing, shared command implementations declared in `main.h`, and `json_writer`.
- Integration role: central CLI/router for all bpftool subcommands; owns global output state consumed across the codebase.
- Risks: global mutable state makes command code simple but tightly coupled; batch parser is quote-aware but deliberately simple and may not match shell semantics; signing option validation is centralized here, so subcommands assume globals are consistent.
- Study notes: `cmd_select()` and the argument macros in `main.h` define the dominant command-parsing style used everywhere else.

## `sources/bpf-next/tools/bpf/bpftool/main.h`
- Purpose: shared bpftool umbrella header defining CLI macros, globals, helper prototypes, command registration types, and optional-feature shims.
- Important symbols: argument macros (`NEXT_ARG`, `GET_ARG`, `REQ_ARGS`, `BAD_ARG`), global externs, `struct cmd`, `struct obj_refs`, attach/help string constants, pointer conversion helpers, and optional crypto/disassembly wrappers.
- Dependencies: libbpf headers, `skel_internal.h`, kernel BPF headers, `json_writer.h`, and `hashmap`.
- Integration role: binds the whole bpftool codebase together; most translation units include this for globals and helper declarations.
- Risks: heavy inclusion surface increases compile-time coupling; `#pragma GCC poison u8...` deliberately forbids kernel-only integer aliases and can surprise new code; many helpers are weak-linked or feature-gated, so behavior depends on build configuration.
- Study notes: read this first when navigating the subset because it explains shared globals, bootstrap-vs-full command availability, and the helper APIs each command expects.

## `sources/bpf-next/tools/bpf/bpftool/map.c`
- Purpose: implements `bpftool map` operations for listing/showing maps, dumping entries, lookup/update/delete/getnext, pinning, creating maps, queue/stack operations, and freezing maps.
- Important symbols: map-type predicates (`map_is_per_cpu`, `map_is_map_of_maps`, `map_is_map_of_progs`), parsing helpers (`parse_bytes`, `parse_elem`, `alloc_key_value`), output helpers (`print_entry_*`, `show_map_close_*`), and command handlers (`do_show`, `do_dump`, `do_lookup`, `do_update`, `do_create`, etc.).
- Dependencies: libbpf map APIs, BTF dumper hooks from `main.h`, `hashmap` for pinned-path enrichment, and `map_perf_ring.c` via `do_event_pipe`.
- Integration role: one of the largest bpftool front ends, combining generic map metadata introspection with typed/raw element access and BTF-aware formatting.
- Risks: per-CPU value handling requires replicated/aligned buffers and is easy to misuse; parsing for map-of-maps and prog arrays opens subordinate FDs that must be closed carefully; plain-text BTF formatting depends on creating a temporary JSON writer; behavior differs for read-only vs update/open flags.
- Study notes: `parse_elem()` is the key recursive parser for most CRUD commands; `map_dump()` shows the raw-vs-BTF display split clearly.

## `sources/bpf-next/tools/bpf/bpftool/map_perf_ring.c`
- Purpose: implements `bpftool map event_pipe` for consuming `BPF_MAP_TYPE_PERF_EVENT_ARRAY` events through libbpf’s perf buffer interface.
- Important symbols: `struct event_pipe_ctx`, `print_bpf_output()`, `do_event_pipe()`, and signal-driven shutdown via `int_exit()`.
- Configuration: uses `PERF_SAMPLE_RAW | PERF_SAMPLE_TIME`, software event type `PERF_COUNT_SW_BPF_OUTPUT`, `MMAP_PAGE_CNT=16`, optional `cpu` and `index` selectors.
- Dependencies: libbpf perf buffer APIs, shared map parsing from `main.h`, signal handling, and JSON helpers for structured event output.
- Integration role: specialized runtime consumer for perf-event-array maps exposed under the broader `map` command set.
- Risks: global `stop` and signal handlers make it process-wide; only supports perf-event-array maps; JSON output preserves raw payload bytes but does not decode record-specific schemas beyond sample/lost cases.
- Study notes: useful reference for how bpftool bridges kernel perf ring records into either hex/plain or JSON array output.

## `sources/bpf-next/tools/bpf/bpftool/net.c`
- Purpose: implements `bpftool net` commands for showing network BPF attachments and attaching/detaching XDP or TCX programs.
- Important symbols: netlink plumbing (`netlink_open`, `netlink_recv`, `netlink_get_*`), attachment helpers (`parse_attach_type`, `do_attach_detach_xdp`, `do_attach_tcx`, `do_detach_tcx`), display flows (`do_show`, `show_dev_tc_bpf*`, `show_link_netfilter`), and `query_flow_dissector()`.
- Dependencies: rtnetlink, libbpf program query/attach APIs, XDP and TC constants, `netlink_dumper.h`, and `main.h`.
- Integration role: aggregates multiple network attachment sources: XDP via netlink, TC/clsact via rtnetlink, TCX/netkit via `bpf_prog_query_opts`, flow dissector via `bpf_prog_query`, and netfilter via `bpf_link` enumeration.
- Risks: significant kernel-feature variability; several paths silently degrade on old kernels; `do_detach()` passes `NULL` into a `bool overwrite` parameter for XDP detach, which works as false but is stylistically odd; output assembly mixes direct netlink inspection with later BPF queries.
- Study notes: `do_show()` is orchestrator-heavy; read it together with `netlink_dumper.c` to follow how raw nlattrs become user-visible records.

## `sources/bpf-next/tools/bpf/bpftool/netlink_dumper.c`
- Purpose: decodes rtnetlink attributes for XDP and TC BPF attachments and emits them through shared `NET_*` macros.
- Important symbols: `do_xdp_dump_one()`, `do_xdp_dump()`, `do_bpf_filter_dump()`, `do_bpf_act_dump()`, `do_filter_dump()`, and helper `xdp_dump_prog_id()`.
- Dependencies: libbpf nlattr helpers, rtnetlink/tc action headers, `netlink_dumper.h`, and globals from `main.h`.
- Integration role: formatting/decoding layer used by `net.c` after netlink message collection.
- Risks: assumes attribute trees conform to expected kernel layout; only handles BPF-specific TC actions/filters and ignores other action kinds; heavy macro-based emission obscures control flow.
- Study notes: this file is intentionally narrow: parse nested nlattrs, extract IDs/names, and emit JSON/plain in one pass.

## `sources/bpf-next/tools/bpf/bpftool/netlink_dumper.h`
- Purpose: defines output macros that abstract JSON vs plain-text emission for net/XDP/TC dumping code.
- Important symbols: `NET_START_OBJECT`, `NET_END_OBJECT*`, `NET_START_ARRAY`, `NET_END_ARRAY`, `NET_DUMP_UINT`, `NET_DUMP_STR`, and related helpers.
- Dependencies: relies on global `json_output` and `json_wtr` from `main.h`.
- Integration role: keeps `net.c` and `netlink_dumper.c` concise by centralizing dual-format rendering patterns.
- Risks: macro-based control flow can hide braces and make debugging harder; macros directly write to `stdout`/`json_wtr`, so they are not reusable outside bpftool’s global-output model.
- Study notes: understanding these macros makes the net-related files much easier to read.

## `sources/bpf-next/tools/bpf/bpftool/perf.c`
- Purpose: implements `bpftool perf show|list`, scanning `/proc/*/fd` and using `bpf_task_fd_query()` to find perf-event-based BPF attachments.
- Important symbols: `has_perf_query_support()`, `show_proc()`, `print_perf_json()`, `print_perf_plain()`, `do_show()`.
- Dependencies: kernel task FD query API via libbpf, `/proc` filesystem scanning, and JSON helpers from `main.h`.
- Integration role: diagnostic surface for tracepoints/kprobes/uprobes/raw_tracepoints reached through perf-event file descriptors rather than `bpf_link`.
- Risks: support detection keys off errno `524` (`ENOTSUPP`) numerically; full `/proc` scan is potentially expensive and permission-sensitive; only prints attachment types supported by `bpf_task_fd_query()`.
- Study notes: unlike `link.c`, this command is process-centric rather than object-centric.

## `sources/bpf-next/tools/bpf/bpftool/pids.c`
- Purpose: builds and emits per-object PID reference tables using a BPF iterator skeleton, with no-op stubs when skeleton support is compiled out.
- Important symbols: `build_obj_refs_table()`, `delete_obj_refs_table()`, `emit_obj_refs_json()`, `emit_obj_refs_plain()`, `add_ref()`, and the feature-gated stub/real split under `BPFTOOL_WITHOUT_SKELETONS`.
- Dependencies: generated iterator skeletons (`skeleton/pid_iter.h`, `pid_iter.skel.h`), libbpf iterator APIs, `hashmap`, and globals from `main.h`.
- Integration role: enrichment backend used by `map.c` and `link.c` to show which processes reference a given BPF object and, when available, its `bpf_cookie`.
- Risks: silently degrades to “no refs” support when iterators/skeletons are unavailable; iterator buffer parsing assumes exact multiples of `struct pid_iter_entry`; deduplication is PID-based only.
- Study notes: this is a good example of bpftool using its own generated skeletons internally, and of how build-time feature gates swap full implementations for inert stubs.
