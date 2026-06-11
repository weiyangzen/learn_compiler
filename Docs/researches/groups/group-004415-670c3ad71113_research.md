## `sources/bpf-next/tools/bootconfig/main.c`
- Purpose: CLI for inspecting, applying, and removing bootconfig blobs either as standalone bootconfig text files or as trailers appended to initrd/initramfs images.
- Important symbols: `BOOTCONFIG_FOOTER_SIZE` models the on-disk trailer layout `[size][csum][magic]`; `load_xbc_from_initrd()` validates trailer magic, little-endian size/checksum, and parses the extracted config with `xbc_init()`; `apply_xbc()` appends aligned config data plus footer; `delete_xbc()` truncates an existing appended config; `show_xbc()` auto-detects initrd-with-footer vs small plain bootconfig file.
- Presentation logic: `xbc_show_compact_tree()` reconstructs nested dotted keys into brace form, while `xbc_show_list()` prints flattened `key = value` lines. `xbc_show_value()` chooses `'` or `"` depending on embedded quotes.
- Dependencies: libc/POSIX I/O, `<linux/bootconfig.h>`, and the XBC parser/runtime (`xbc_*` APIs such as `xbc_init`, `xbc_calc_checksum`, tree traversal macros, checksum/info helpers).
- Integration role: this is the core binary consumed directly by users and indirectly by the shell helpers in `scripts/xbc.sh`, `bconf2ftrace.sh`, and tests.
- Risks/study notes: `load_xbc_fd()` assumes a single `read()` returns the requested size and does not retry short reads; several success paths return without freeing intermediate buffers on later parse/checksum failures unless caller cleans up; rollback in `apply_xbc()` handles partial writes, but corruption is still possible if `ftruncate()` rollback fails.

## `sources/bpf-next/tools/bootconfig/scripts/bconf2ftrace.sh`
- Purpose: translates a bootconfig file into live `tracefs`/`debugfs` writes so boot-time ftrace configuration can be tested interactively.
- Important symbols/functions: `run_cmd()` optionally echoes-only or actually `eval`s writes; `set_value_of()` and `set_array_of()` map bootconfig keys to tracefs files; histogram builders (`print_one_histogram`, `print_hist_actions`, `setup_histograms`) serialize bootconfig histogram trees into ftrace trigger syntax.
- Dependencies: sources `ftrace.sh` for optional initialization and `xbc.sh` for parsing via the `bootconfig -l` output; relies on mounted `tracefs` or `debugfs/tracing`, root privileges for `--apply`, and many tracefs control files.
- Integration role: bridge from declarative bootconfig syntax to runtime tracing state, useful for validating configs before embedding them into initrd.
- Risks/study notes: extensive use of unquoted shell expansions and `eval` means values containing shell metacharacters or spaces can misbehave; correctness depends on exact bootconfig flattened key layout produced by `bootconfig -l`; root escalation path re-execs via `sudo` with positional arguments reconstructed manually.

## `sources/bpf-next/tools/bootconfig/scripts/ftrace.sh`
- Purpose: utility library for resetting ftrace state to a known baseline.
- Important symbols/functions: `initialize_ftrace()` disables tracing, clears tracer/filters/triggers/probes/synthetic events, clears trace buffer, then reenables tracing; `reset_trigger_file()` removes action triggers first, then regular triggers, using the `!cmd` tracefs removal convention.
- Dependencies: meant to be sourced from within a tracefs directory or invoked with `cd $TRACEFS`; depends entirely on the kernel’s tracing control-file ABI.
- Integration role: used by `bconf2ftrace.sh --init` to ensure live application tests start from a clean tracing environment.
- Risks/study notes: shell code assumes files/globs exist and can emit noisy failures on unusual kernels; parsing trigger files with `cut`/`grep` is heuristic and tied to current tracefs text formatting.

## `sources/bpf-next/tools/bootconfig/scripts/ftrace2bconf.sh`
- Purpose: reverse-translates current live ftrace configuration into bootconfig syntax.
- Important symbols/functions: `emit_kv()` prints flattened bootconfig assignments; `global_options()`, `instance_options()`, and `event_options()` read tracefs state and emit corresponding keys; unresolved histogram dependencies are retried through `UNRESOLVED_EVENTS` because hist triggers may reference variables defined elsewhere.
- Dependencies: mounted `tracefs`/`debugfs`, current kernel tracing files, and text parsing through `cat`, `grep`, `sed`, `ls`.
- Integration role: round-trip companion to `bconf2ftrace.sh`, enabling extraction of a boot-time config from an already tuned runtime tracing session.
- Risks/study notes: some state cannot round-trip faithfully, and the script explicitly warns about lost wildcard expressions for graph/ftrace filters; it retries unresolved histogram variable ordering only three times, so cyclic or more complex dependencies still fail.

## `sources/bpf-next/tools/bootconfig/scripts/xbc.sh`
- Purpose: thin shell parsing layer over the `bootconfig` binary’s `-l` flattened output.
- Important symbols/functions: `xbc_init()` materializes flattened config into a temp file; `xbc_get_val()` tokenizes values into one-per-line output; `xbc_has_key()`, `xbc_has_branch()`, and `xbc_subkeys()` provide simple key/prefix queries for other scripts.
- Dependencies: executable `bootconfig` binary either adjacent to the script or discoverable in `PATH`; standard POSIX shell tools (`grep`, `cut`, `sed`, `xargs`, `mktemp`).
- Integration role: shared library used by both ftrace conversion scripts so they do not parse native bootconfig syntax directly.
- Risks/study notes: parsing is regex/text based, not schema-aware; keys are interpolated directly into `grep` patterns, so regex metacharacters in key names would be unsafe; temp file cleanup relies on `trap` and per-process globals.

## `sources/bpf-next/tools/bootconfig/test-bootconfig.sh`
- Purpose: end-to-end regression script for the bootconfig binary.
- Important coverage: basic show/apply/delete flows, initrd size/alignment math, idempotent reapply, checksum/error-message expectations, max node/file size boundaries, `+=` vs `:=`, quote preservation, repeated trees, trailing-space behavior, parse line/column reporting, and sample good/bad config corpora.
- Important symbols/functions: `xpass()`/`xfail()` wrap expected-success/expected-failure cases and count failures; generated temp files emulate initrd and config inputs.
- Dependencies: `bootconfig` executable, shell utilities (`dd`, `awk`, `base64`, `wc`, `diff`, `grep`), and `samples/` test data referenced by glob.
- Integration role: primary black-box validation for `tools/bootconfig`.
- Risks/study notes: assumes GNU-ish tool behavior (`base64 -w0`, `mktemp` templates, `expr` arithmetic); tests validate observable CLI behavior, not internal XBC tree invariants.

## `sources/bpf-next/tools/bpf/Makefile`
- Purpose: top-level build script for standalone BPF userland tools `bpf_jit_disasm`, `bpf_dbg`, `bpf_asm`, plus delegated sub-builds for `bpftool` and `resolve_btfids`.
- Important configuration: computes `srctree` robustly for in-tree/out-of-tree builds; probes features through `tools/build/Makefile.feature`; conditionally adds `DISASM_FOUR_ARGS_SIGNATURE` and `DISASM_INIT_STYLED` for libbfd API compatibility.
- Build graph: bison/flex generate `bpf_exp.yacc.c` and `bpf_exp.lex.c`; `bpf_jit_disasm` links against `-lopcodes -lbfd -ldl`, `bpf_dbg` against `-lreadline`, `bpf_asm` against generated parser objects.
- Integration role: parent entrypoint for the classic BPF user tools suite under `tools/bpf/`.
- Risks/study notes: feature gating is crucial because multiple downstream binaries depend on unstable external APIs (`libbfd`, `opcodes`, readline); skipping feature checks for some targets avoids unnecessary dependency probing during clean-only workflows.

## `sources/bpf-next/tools/bpf/bpf_asm.c`
- Purpose: minimal front-end for the low-level classic BPF assembler.
- Important symbols: external `bpf_asm_compile(FILE *fp, bool cstyle)` performs the real work; `-c` toggles pretty C-style output instead of raw instruction blob emission.
- Dependencies: stdio and the separate assembler implementation linked elsewhere in this toolset.
- Integration role: tiny CLI wrapper that selects input source and output style, keeping main logic isolated in the compiler/parser code.
- Risks/study notes: on `fopen()` failure it silently falls back to `stdin` instead of treating the filename as fatal, which can hide user mistakes.

## `sources/bpf-next/tools/bpf/bpf_dbg.c`
- Purpose: interactive classic BPF debugger and simulator for stepping packet captures through cBPF programs.
- Important state: global `bpf_image`, register history (`bpf_regs`, `bpf_curr`), breakpoint table, and mmap’d pcap file tracking. `struct bpf_regs` models A/X/M scratch memory, return value/state, and PC.
- Important execution paths: `cmd_load_bpf()` parses tcpdump-style decimal instruction blobs; `bpf_runnable()` validates kernel acceptance with `SO_ATTACH_FILTER`; `bpf_single_step()` interprets many cBPF opcodes directly; `cmd_run`, `cmd_step`, `cmd_breakpoint`, and `cmd_select` operate over pcap packets.
- UI dependencies: GNU readline/history for shell interaction and completion; pcap parsing is manual via local `pcap_*` structs, assuming classic host-endian tcpdump magic `0xa1b2c3d4`.
- Integration role: developer aid for validating and inspecting cBPF behavior outside the kernel fast path.
- Risks/study notes: emulator coverage is intentionally incomplete for unsupported opcodes/extensions; `BPF_LDX_W | BPF_LEN` appears to assign `A` instead of `X`, which is worth double-checking; pcap parsing is simplistic and rejects alternate-endian/pcapng formats.

## `sources/bpf-next/tools/bpf/bpf_jit_disasm.c`
- Purpose: extracts the most recent kernel BPF JIT image from kernel logs or a saved log file and disassembles it via libbfd/opcodes, or writes the raw image to disk.
- Important symbols/functions: `get_last_jit_image()` regex-scans logs for `flen=... proglen=... pass=... image=...`, then parses subsequent `JIT code` hex dumps into a byte buffer; `get_asm_insns()` opens the current executable with BFD to pick target arch/mach and disassemble bytes.
- Dependencies: libbfd, libopcodes, regex, `klogctl()` for kernel log access, and `tools/dis-asm-compat.h` compatibility helpers.
- Integration role: complements kernel JIT debugging when `/proc/sys/net/core/bpf_jit_enable=2` emits native code dumps.
- Risks/study notes: log parsing is format-fragile and assumes current kernel printk conventions; uses `assert()` heavily, so malformed environments can abort rather than fail gracefully; only the “last” matched JIT image is processed.

## `sources/bpf-next/tools/bpf/bpftool/Makefile`
- Purpose: complex build/orchestration script for `bpftool`, including libbpf bootstrap builds, optional LLVM/libbfd/crypto support, and CO-RE skeleton generation.
- Important configuration: builds two libbpf variants (`LIBBPF` and host-side `LIBBPF_BOOTSTRAP`); feature tests gate LLVM JIT disassembly, libbfd fallback, libcap support, libelf-zstd, and disassembler ABI differences; `SKIP_LLVM`, `SKIP_LIBBFD`, and `SKIP_CRYPTO` intentionally prune optional features.
- Build graph: bootstrap `bpftool` generates `vmlinux.h` and `.skel.h` from BTF when available; main binary links `disasm.o` from `kernel/bpf/disasm.c`; includes non-exported libbpf internal headers required by bpftool.
- Integration role: central packaging/build entrypoint for the broader bpftool CLI and its self-hosted code generation steps.
- Risks/study notes: feature-dependent `SRCS` pruning means behavior can vary significantly across build environments; multiple host/target toolchains are involved, so bootstrap vs final build mismatches are a common study area.

## `sources/bpf-next/tools/bpf/bpftool/btf.c`
- Purpose: implements `bpftool btf` commands for listing BTF objects and dumping BTF in raw or generated C form.
- Important symbols/functions: `dump_btf_type()` pretty-prints each BTF kind in plain or JSON output; `dump_btf_c()` emits `vmlinux.h`-style C declarations plus kfunc prototypes; `sort_btf_c()` stabilizes dump order via `struct sort_datum` ranking/name/disambiguation hashes; `merge_btf_files()` combines multiple split BTF files against a base and deduplicates them.
- Dependencies: libbpf BTF/object APIs, `json_writer`, shared CLI helpers from `main.h`, and kernel BTF queries (`bpf_btf_get_fd_by_id`, `bpf_prog_get_info_by_fd`, etc.).
- Integration role: core metadata/introspection command set inside bpftool; also supports bootstrap codegen workflows through C-format dumps.
- Risks/study notes: supports many source modes (`id`, `prog`, `map`, `file`) and root type filtering, so argument-path interactions are the main complexity; module BTF handling depends on a correct base BTF and can fail subtly if `-B`/sysfs base resolution is wrong.

## `sources/bpf-next/tools/bpf/bpftool/btf_dumper.c`
- Purpose: runtime data dumper that interprets raw bytes according to BTF types, plus utilities for printing standalone type signatures and source line info.
- Important symbols/functions: `btf_dumper_type()` dispatches by BTF kind; handlers cover integers/bitfields, enums, enums64, structs/unions, arrays, pointers, vars, and datasecs. `dump_prog_id_as_func_ptr()` optionally renders pointer values as `prog_name/prog_id` when the pointee type resolves to a function prototype.
- Bitfield/int logic: `btf_dumper_bitfield()`, `btf_int128_shift()`, and `btf_dumper_int_bits()` manage endian-aware extraction of arbitrary-width fields and 128-bit integers.
- Signature generation: `btf_dump_func()` and `__btf_dumper_type_only()` build C-like textual type/function declarations for display helpers.
- Integration role: shared support layer for bpftool commands that need structured value printing or annotated source/line output.
- Risks/study notes: correctness is heavily endian- and layout-sensitive; only a subset of BTF kinds are renderable as runtime values, with unsupported kinds producing placeholder text or errors.

## `sources/bpf-next/tools/bpf/bpftool/cfg.c`
- Purpose: constructs and prints a DOT-format control-flow graph for translated eBPF programs.
- Important symbols/data structures: `struct cfg` owns function list; `struct func_node` partitions pseudo-call subprograms; `struct bb_node` models basic blocks; `struct edge_node` models fallthrough/jump relationships.
- Important algorithms: `cfg_partition_funcs()` splits the instruction stream on `BPF_PSEUDO_CALL` targets; `func_partition_bb_head()/tail()` identify block boundaries from jump targets and successors; `func_add_special_bb()` inserts ENTRY/EXIT dummies; `cfg_dump()` emits Graphviz subgraphs per function and uses `dump_xlated_for_graph()` for instruction labels.
- Dependencies: Linux list macros, BPF instruction encoding helpers, and `xlated_dumper` formatting routines.
- Integration role: backs bpftool CFG visualization for inspected xlated programs.
- Risks/study notes: CFG construction is purely structural and assumes verifier-accepted instruction streams; memory allocation failures abort graph build silently apart from `p_err`; no cross-function call edges are emitted beyond subgraph partitioning.

## `sources/bpf-next/tools/bpf/bpftool/cfg.h`
- Purpose: minimal public declaration for CFG dumping support.
- Important symbol: `dump_xlated_cfg(struct dump_data *dd, void *buf, unsigned int len, bool opcodes, bool linum)`.
- Dependencies: `xlated_dumper.h` for `struct dump_data` and shared formatting types.
- Integration role: small interface boundary allowing other bpftool modules to request DOT CFG output without exposing internal CFG structures.
- Risks/study notes: header is intentionally narrow; most behavior and invariants live entirely in `cfg.c`.

## `sources/bpf-next/tools/bpf/bpftool/cgroup.c`
- Purpose: implements `bpftool cgroup` commands for showing, traversing, attaching, and detaching BPF programs on cgroup v2 hierarchies.
- Important symbols/functions: `cgroup_attach_types[]` enumerates queried attach points; `parse_attach_type()` accepts both canonical libbpf names and legacy shorthand; `show_bpf_prog()` resolves program metadata, optional attach BTF names, and renders JSON/plain output; `do_show_tree()` walks a cgroup tree via `nftw()`.
- Dependencies: libbpf map/prog/BTF APIs, filesystem traversal (`ftw.h`, `/proc/mounts`), kernel cgroup query/attach syscalls, and shared helpers from `main.h`.
- Integration role: bpftool’s cgroup-facing operational surface for attachment inspection and management.
- Risks/study notes: many attach types may legitimately return `EINVAL`, and code treats that as expected during discovery; global `btf_vmlinux`/`btf_vmlinux_id` caching affects attach BTF name resolution; tree walk errors are flattened into sentinel returns to avoid duplicate reporting.

## `sources/bpf-next/tools/bpf/bpftool/common.c`
- Purpose: shared utility layer for bpftool covering error/info output, rlimit handling, bpffs/tracefs mounting, pinned-object access, object-type parsing, kernel config reading, and assorted FD/name helpers.
- Important symbols/functions: `p_err()`/`p_info()` centralize human vs JSON diagnostics; `known_to_need_rlimit()` probes whether the kernel still requires `RLIMIT_MEMLOCK`; `open_obj_pinned*()`, `prog_parse_fd*()`, and `map_parse_fd*()` normalize object selection by id/name/tag/pinned path; `read_kernel_config()` parses `/boot/config-*` or `/proc/config.gz`.
- Dependencies: libbpf, zlib, mount/statfs/syscall interfaces, `/proc`/`/sys` file formats, and shared globals/options from `main.h`.
- Integration role: foundational plumbing used broadly across bpftool subcommands.
- Risks/study notes: behavior depends on ambient filesystem mounts and kernel procfs/sysfs formats; name/tag-based object lookup can match multiple objects and forces callers to handle ambiguity; mount helpers deliberately mutate mount propagation and may fail on containerized systems.

## `sources/bpf-next/tools/bpf/bpftool/feature.c`
- Purpose: implements `bpftool feature` probing and builtin-name listing.
- Important symbols/functions: `probe_*` helpers test syscall presence, kernel config options, program/map type support, helper availability, and ISA/verifier features (`bounded loops`, `v2/v3/v4` ISA extensions, large instruction limits). `section_*()` groups output into JSON/plain/macro modes.
- Dependencies: libbpf probing APIs, optional libcap for privilege dropping/unprivileged mode, procfs/sysfs reads, network device indices for offload probing, and shared bpftool helpers.
- Integration role: discovery/compatibility surface for users and build/test scripts needing structured capability information.
- Risks/study notes: probes intentionally execute small BPF loads and can depend on privileges, verifier behavior, or offload driver quirks; macro output mode suppresses some runtime-only probes; helper support detection sometimes infers capability from verifier log text, which is inherently string-fragile.
