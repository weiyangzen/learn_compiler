## `sources/bpf-next/tools/bpf/bpftool/prog.c`
- Purpose: main `bpftool prog` command implementation. It covers listing/showing programs, dumping xlated/JITed instructions, pin/load/loadall, attach/detach, test-run, tracelog streaming, optional loader execution, and profiling.
- Important symbols: `parse_attach_type()`, `prep_prog_info()`, `show_prog_metadata()`, `prog_dump()`, `do_run()`, `load_with_options()`, `try_loader()`, `do_profile()`. Globals like `prog_table`, `refs_table`, `json_output`, `show_pinned`, `use_loader`, `verifier_logs`, `sign_progs` drive behavior.
- Dependencies/integration: heavily tied to libbpf/libbpf internals, kernel BPF syscalls, BTF dumping, `xlated_dumper.*`, pinned-object/reference tables from `main.h`, and generated skeleton `profiler.skel.h`. It is effectively the CLI orchestration layer over multiple bpftool subsystems.
- Risks/study notes: lots of kernel-version-sensitive branches (`ENODEV`, attach types, BTF availability, loader support). Memory/layout handling is subtle in `prep_prog_info()` and metadata parsing; instruction dump paths depend on kernel symbol visibility and `kernel.kptr_restrict`. Profile mode mixes BPF skeleton attach with perf-event setup and signal-driven cleanup, so resource-leak/error-path review is worthwhile.

## `sources/bpf-next/tools/bpf/bpftool/sign.c`
- Purpose: OpenSSL-backed helpers for program signing and certificate registration used by loader/signing flows.
- Important symbols: `read_private_key()`, `read_x509()`, `register_session_key()`, `bpftool_prog_sign()`, and `DISPLAY_OSSL_ERR` for conditional OpenSSL error draining.
- Dependencies/integration: depends on OpenSSL BIO/EVP/PEM/CMS APIs, Linux keyring syscall `add_key`, and globals from `main.h` such as `private_key_path` and `cert_path`. `prog.c:try_loader()` calls both signing and key registration.
- Risks/study notes: encoding detection for X.509 is heuristic; signatures are detached CMS with explicit options, so interoperability depends on kernel expectations. Error handling is mostly negative errno-style but mixed with OpenSSL state, so debugging failed signing usually requires following both return codes and queued OpenSSL errors.

## `sources/bpf-next/tools/bpf/bpftool/skeleton/pid_iter.bpf.c`
- Purpose: BPF iterator program that walks `task_file` entries and emits `(pid, object id, comm, optional bpf_cookie)` records for open BPF objects.
- Important symbols: local enum `bpf_obj_type`, `get_obj_id()`, `get_bpf_cookie()`, and `SEC("iter/task_file") int iter(...)`. `obj_type` is a volatile rodata selector supplied from userspace.
- Dependencies/integration: CO-RE program built against `vmlinux.h`, using `pid_iter.h` output layout and kernel symbols such as `bpf_prog_fops`, `bpf_map_fops`, `bpf_link_fops`, `btf_fops`. It supports bpftool’s PID/reference discovery for BPF objects.
- Risks/study notes: relies on kernel fops symbol matching and struct layouts being CO-RE-readable; link-cookie extraction only works for perf-event links when enum value exists. Good file for studying how bpftool uses iterators plus `__ksym` and `preserve_access_index` to introspect kernel-owned objects.

## `sources/bpf-next/tools/bpf/bpftool/skeleton/pid_iter.h`
- Purpose: shared ABI for iterator output records.
- Important symbols: `struct pid_iter_entry` with `id`, `pid`, `bpf_cookie`, `has_bpf_cookie`, `comm[16]`.
- Dependencies/integration: consumed by the BPF iterator program and corresponding userspace reader in bpftool; field order/layout matters.
- Risks/study notes: small header, but ABI-sensitive. Any change must stay synchronized with readers and with the comment in `pid_iter.bpf.c` referencing `main.h` enum alignment.

## `sources/bpf-next/tools/bpf/bpftool/skeleton/profiler.bpf.c`
- Purpose: fentry/fexit profiler program that samples perf-event counters around target BPF program execution and accumulates per-metric deltas.
- Important symbols: maps `events`, `fentry_readings`, `accum_readings`, `counts`; rodata `num_cpu`, `num_metric`; `BPF_PROG(fentry_XXX)` and `BPF_PROG(fexit_XXX)`.
- Dependencies/integration: paired with `profiler.skel.h` in `prog.c` profile mode. Userspace resizes maps, sets attach target, opens perf events, then reads accumulated per-CPU results back from maps.
- Risks/study notes: fixed `MAX_NUM_METRICS=4` matches userspace cap; key math for perf-event array indexing is easy to get wrong. The design samples “before” and “after” values and accumulates only if an fentry reading exists, which is important for interpreting counts.

## `sources/bpf-next/tools/bpf/bpftool/struct_ops.c`
- Purpose: `bpftool struct_ops` command implementation for listing, dumping, registering, and unregistering `BPF_MAP_TYPE_STRUCT_OPS` maps.
- Important symbols: cached `btf_vmlinux`, `map_info_type_id`, `map_info_alloc()`, `get_next_struct_ops_map()`, `do_search()/do_one_id()`, `do_register()`, `do_unregister()`, `__do_dump()`.
- Dependencies/integration: depends on kernel vmlinux BTF, libbpf struct_ops attach APIs, JSON/BTF dumping, and bpffs pinning helpers. It adapts dynamically to running-kernel `struct bpf_map_info` size using BTF instead of compile-time struct size.
- Risks/study notes: strongly version-coupled to kernel BTF availability and `btf_vmlinux_value_type_id`. Registration flow distinguishes plain struct_ops maps from `BPF_F_LINK` cases; that split is key to understanding link pinning and cleanup behavior.

## `sources/bpf-next/tools/bpf/bpftool/token.c`
- Purpose: `bpftool token show/list` implementation that reports delegated bpffs mount options relevant to BPF token permissions.
- Important symbols: `sets[]` mapping output headers to mount option keys, `has_delegate_options()`, `get_delegate_value()`, `show_token_info_*()`, `show_token_info()`.
- Dependencies/integration: reads `/proc/mounts` via `mntent` and formats either plain text or JSON. It does not query kernel BPF APIs directly; it interprets mount metadata.
- Risks/study notes: parsing mutates duplicated option strings with `strtok_r`, so callers must duplicate input as done here. Behavior is limited to mount options present in `/proc/mounts`; no deeper validation of token semantics occurs.

## `sources/bpf-next/tools/bpf/bpftool/tracelog.c`
- Purpose: `bpftool tracelog` implementation for streaming `trace_pipe`.
- Important symbols: `get_tracefs_pipe()`, `validate_tracefs_mnt()`, `exit_tracelog()`, `do_tracelog()`, globals `trace_pipe_fd` and `buff`.
- Dependencies/integration: uses tracefs mount discovery, optional auto-mount via `mount_tracefs()`, JSON writer support, and signal handlers for clean shutdown.
- Risks/study notes: infinite read loop is intentionally blocking and signal-driven. Mount discovery is pragmatic rather than exhaustive; failure modes depend on tracefs permissions, mounting policy, and whether `block_mount` forbids automatic mounting.

## `sources/bpf-next/tools/bpf/bpftool/xlated_dumper.c`
- Purpose: reusable helpers for formatting translated BPF instructions, resolving helper/subprog/map immediates, and mapping JIT call addresses to kernel symbols.
- Important symbols: `kernel_syms_load()/search()/destroy()`, `print_call()`, `print_imm()`, `dump_xlated_json()`, `dump_xlated_plain()`, `dump_xlated_for_graph()`.
- Dependencies/integration: consumes `struct dump_data` from `xlated_dumper.h`, `disasm.h` callbacks, libbpf BTF/line-info helpers, and `/proc/kallsyms`. `prog.c` uses it for xlated and CFG/JIT output.
- Risks/study notes: kallsyms parsing and address visibility are fragile under `kptr_restrict`. Instruction iteration handles double-width `LD_IMM64` specially; that control flow is central to understanding correct offset/proto/line-info emission.

## `sources/bpf-next/tools/bpf/bpftool/xlated_dumper.h`
- Purpose: shared dump-time data model and function declarations for instruction dumping.
- Important symbols: `struct kernel_sym`, `struct dump_data`, and prototypes for symbol loading/search and dump modes.
- Dependencies/integration: included by `prog.c` and `xlated_dumper.c`; carries BTF, func-info, line-info, JIT symbol arrays, and a scratch buffer for formatting.
- Risks/study notes: effectively part of bpftool’s internal dumping ABI. `scratch_buff` sizing and pointer fields reflect assumptions used by disassembly callbacks.

## `sources/bpf-next/tools/bpf/resolve_btfids/Makefile`
- Purpose: host-build recipe for `resolve_btfids`, including private builds of libbpf and libsubcmd plus libelf/zlib linkage.
- Important symbols/config: `HOST_OVERRIDES`, `OUTPUT`, `LIBBPF_SRC`, `SUBCMD_SRC`, `BPFOBJ`, `SUBCMDOBJ`, `HOSTCFLAGS_resolve_btfids`, `LIBELF_LIBS`, `ZLIB_LIBS`.
- Dependencies/integration: builds as a host tool, not target kernel code. It relies on `tools/build/Makefile.include`, pkg-config for `libelf`/`zlib`, and install-header steps from libbpf/subcmd.
- Risks/study notes: static linking path differs from dynamic via `EXTRA_LDFLAGS`; header install and output-directory assumptions matter for out-of-tree builds. Good starting point for understanding how kernel host tools vendor their dependencies.

## `sources/bpf-next/tools/bpf/resolve_btfids/main.c`
- Purpose: resolves `__BTF_ID__...` symbols inside `.BTF_ids`, patches IDs, emits raw `.BTF`/`.BTF.base` blobs, and can patch a `.BTF_ids` blob back into an ELF.
- Important symbols: ELF scan/patch pipeline `elf_collect() -> symbols_collect() -> load_btf() -> btf2btf() -> finalize_btf() -> symbols_resolve() -> symbols_patch()`. Data structures `struct object`, `struct btf_id`, `struct btf2btf_context`, and kfunc implicit-arg rewrite logic are central.
- Dependencies/integration: uses libelf, libbpf BTF APIs, kernel RB trees/zalloc helpers, and parse-options. It is build-time tooling for kernel/BPF objects that embed `.BTF_ids`.
- Risks/study notes: endianness handling of `.BTF_ids` is explicit and easy to miss; set/set8 sorting mutates raw section data; warnings can be promoted to fatal. The newer `btf2btf()` path is especially important: it rewrites BTF for kfuncs with `KF_IMPLICIT_ARGS`, so this tool now affects both ID resolution and emitted BTF semantics.

## `sources/bpf-next/tools/certs/print-cert-tbs-hash.sh`
- Purpose: computes the TBSCertificate hash used for blacklist key descriptions.
- Important symbols/config: strict shell mode, `RANGE_AND_DIGEST_RE`, DER/PEM autodetection via `openssl x509`, ASN.1 parsing via `openssl asn1parse`, and digest normalization against `openssl list -digest-commands`.
- Dependencies/integration: shell pipeline around OpenSSL, `sed`, `dd`, `awk`. Output is intended to feed kernel blacklist-keyring workflows.
- Risks/study notes: ASN.1 parsing is line-format dependent and assumes specific `openssl asn1parse` output shapes. It is operational tooling rather than library code, so portability and quoting are more relevant than algorithmic complexity.

## `sources/bpf-next/tools/cgroup/iocost_coef_gen.py`
- Purpose: destructive/non-destructive benchmark generator for `io.cost.model` coefficients using `fio`.
- Important symbols/config: CLI knobs for device/testfile selection, duration, block sizes, queue depths, jobs; helpers `dir_to_dev()`, `create_testfile()`, `run_fio()`, `restore_elevator_nomerges()`.
- Dependencies/integration: depends on external commands `findmnt`, `pv`, `dd`, `fio`, sysfs scheduler knobs, and emits a single line formatted for cgroup v2 `io.cost.model`.
- Risks/study notes: explicitly destructive on raw devices, temporarily changes scheduler/merge settings, and assumes enough privilege. Benchmark interpretation depends heavily on device saturation and current system state.

## `sources/bpf-next/tools/cgroup/iocost_monitor.py`
- Purpose: drgn-based live monitor for blk-iocost device and per-cgroup state.
- Important symbols: `BlkgIterator`, `IocStat`, `IocgStat`, regex filtering, and kernel symbol reads like `blkcg_root`, `blkcg_policy_iocost`, `IOC_RUNNING`, `VTIME_PER_SEC`.
- Dependencies/integration: requires drgn plus a kernel with iocost symbols/types available. It walks radix trees and kernel linked lists directly and prints either table output or line-delimited JSON objects.
- Risks/study notes: tightly coupled to kernel internal layouts and symbol names, so it is version-fragile by design. Good study target for how tooling reads controller state unavailable through stable userspace APIs.

## `sources/bpf-next/tools/cgroup/memcg_shrinker.py`
- Purpose: prints the largest memcg shrinkers by scanning cgroup and debugfs shrinker state.
- Important symbols: `scan_cgroups()`, `scan_shrinkers()`, `main()`.
- Dependencies/integration: plain Python over `/sys/fs/cgroup` and `/sys/kernel/debug/shrinker`; correlates shrinker count entries by inode number.
- Risks/study notes: simple and effective, but assumes debugfs format stability and accessible mount points. Unknown inode mappings are surfaced as `"unknown"` rather than treated as hard errors.

## `sources/bpf-next/tools/cgroup/memcg_slabinfo.py`
- Purpose: drgn script that reports per-memcg slab usage, including shared-slab-page accounting on newer kernels.
- Important symbols: `find_memcg_ids()`, `detect_kernel_config()`, `slub_get_slabinfo()`, `for_each_slab()`, `cache_show()`. Global `MEMCGS` maps cgroup inode IDs to `mem_cgroup` objects.
- Dependencies/integration: depends on drgn kernel introspection, slab allocator internals, per-CPU/page iteration helpers, and runtime detection of SLUB vs SLAB-ish layouts.
- Risks/study notes: only SLUB is actually supported; shared-slab accounting path is expensive because it walks all slab pages and object cgroup vectors. Very kernel-layout-sensitive, but useful for learning how memcg slab ownership is represented.

## `sources/bpf-next/tools/counter/Makefile`
- Purpose: build/install rules for `counter_example` and `counter_watch_events`.
- Important symbols/config: generated symlink `$(OUTPUT)include/linux/counter.h`, `prepare` dependency, `tools/build/Makefile.include` integration, install into `$(bindir)`.
- Dependencies/integration: builds two small UAPI consumers against the in-tree counter header.
- Risks/study notes: simple host-tool makefile; most integration value is showing the kernel tools pattern for exposing a UAPI header outside the tree.

## `sources/bpf-next/tools/counter/counter_example.c`
- Purpose: minimal example using `/dev/counter0` watches plus event reads.
- Important symbols: static `watches[2]`, `COUNTER_ADD_WATCH_IOCTL`, `COUNTER_ENABLE_EVENTS_IOCTL`, `struct counter_event event_data[2]`.
- Dependencies/integration: depends only on the counter character device UAPI. It configures two count watches on channel 0 and reads paired events indefinitely.
- Risks/study notes: intentionally simple; error handling exits immediately and does not clean up partial watch state. Useful as the smallest possible reference for the watch/read ioctl flow.

## `sources/bpf-next/tools/counter/counter_watch_events.c`
- Purpose: richer counter-event test utility with CLI parsing for arbitrary watch definitions.
- Important symbols: `counter_event_type_name[]`, `counter_component_type_name[]`, `counter_scope_name[]`, `counter_watch_subopts[]`, `print_watch()`, and two-pass getopt/getsubopt parsing in `main()`.
- Dependencies/integration: uses the same counter UAPI as the example but exposes more of it, including loop count, device selection, and dynamic watch arrays.
- Risks/study notes: parser maps suboption enum values onto kernel enum values by subtraction, so layout assumptions matter. `errno` checks after `strtoul/strtol` are not reset before calls, which is a small robustness issue to keep in mind when reviewing.

## `sources/bpf-next/tools/crypto/ccp/Makefile`
- Purpose: builds `dbc_library.so`, a shared helper library for PSP Dynamic Boost Control tooling.
- Important symbols/config: `CFLAGS` include in-tree UAPI/internal headers, `TARGET = dbc_library.so`, shared build rule, `chmod -x` on the `.so`.
- Dependencies/integration: builds only `dbc.c`; Python wrappers load the resulting shared object.
- Risks/study notes: local-path shared library loading means tooling assumes execution from this directory or compatible loader paths.

## `sources/bpf-next/tools/crypto/ccp/dbc.c`
- Purpose: thin C wrapper over `/dev/dbc` ioctls for nonce retrieval, UID setting, and parameter processing.
- Important symbols: `get_nonce()`, `set_uid()`, `process_param()`, and UAPI structs `dbc_user_nonce`, `dbc_user_setuid`, `dbc_user_param`.
- Dependencies/integration: depends on `linux/psp-dbc.h`; exported via `dbc_library.so` and consumed from Python through `ctypes`.
- Risks/study notes: API returns positive `errno` values rather than `-errno`; callers must translate. Assertions enforce non-null pointers but do not replace runtime validation in production contexts.

## `sources/bpf-next/tools/crypto/ccp/dbc.py`
- Purpose: Python ctypes binding for `dbc_library.so`.
- Important symbols: constants for UID/nonce/signature sizes and message tuples, `get_nonce()`, `set_uid()`, `process_param()`, `handle_error()`.
- Dependencies/integration: loads `./dbc_library.so` with `ctypes.CDLL`, wraps device file descriptors, and is imported by CLI/tests.
- Risks/study notes: message constants are single-element tuples by design because `process_param()` expects tuple input and uses `message[0]`. Relative shared-library path and ctypes buffer semantics are the main practical integration concerns.

## `sources/bpf-next/tools/crypto/ccp/dbc_cli.py`
- Purpose: command-line frontend for nonce, UID, and parameter operations against `/dev/dbc`.
- Important symbols: `ERRORS` errno-to-message map, `messages` command map, `_pretty_buffer()`, `parse_args()`, main dispatch over `get-nonce`, `get-param`, `set-param`, `set-uid`.
- Dependencies/integration: imports `dbc.py`, validates signature/UID file sizes, and prints hex-formatted results.
- Risks/study notes: command/message compatibility is enforced by string prefix checks (`get` vs `set`). Error presentation is friendlier than the lower layers, so this is the best entry point for operational behavior.

## `sources/bpf-next/tools/crypto/ccp/test_dbc.py`
- Purpose: unittest suite for DBC behavior across unsupported, secured, and unfused systems.
- Important symbols: `DynamicBoostControlTest` base class, `system_is_secured()`, test classes `TestUnsupportedSystem`, `TestInvalidIoctls`, `TestInvalidSignature`, `TestUnFusedSystem`.
- Dependencies/integration: imports `dbc.py`, optionally `ioctl_opt`, inspects sysfs CCP state, and talks to `/dev/dbc`.
- Risks/study notes: tests are environment-dependent and sometimes intentionally mutate device state, with sleeps to respect device timing. Good source for expected errno contracts and state-machine sequencing.

## `sources/bpf-next/tools/crypto/tcrypt/tcrypt_speed_compare.py`
- Purpose: compares two `tcrypt` speed-test logs and prints per-case and aggregate deltas.
- Important symbols: `parse_title()`, `parse_item()`, `parse()`, `merge()`, `format()`.
- Dependencies/integration: pure Python log parser; meant to sit after kernel-module benchmark workflows described in the docstring.
- Risks/study notes: merge assumes base/new logs have identical algorithm/op ordering and item counts. Output mixes per-row percentage changes with a simple average and a total-difference metric, so interpretation should be cautious.

## `sources/bpf-next/tools/debugging/Makefile`
- Purpose: minimal install-oriented makefile for `kernel-chktaint`.
- Important symbols/config: `PREFIX`, `BINDIR`, `INSTALL`, `TARGET`, install rule.
- Dependencies/integration: no build recipe beyond default target presence; primarily packaging glue.
- Risks/study notes: this file assumes `kernel-chktaint` is already present/executable in the directory. It is more deployment metadata than build logic.

## `sources/bpf-next/tools/dma/Makefile`
- Purpose: build/install rules for `dma_map_benchmark`.
- Important symbols/config: generated UAPI symlink `include/linux/map_benchmark.h`, `prepare`, and direct compile rule for `dma_map_benchmark.c`.
- Dependencies/integration: standard kernel-tools pattern with `tools/build/Makefile.include`.
- Risks/study notes: direct compile rule bypasses per-object build indirection used in some sibling tools, so customization hooks are limited.

## `sources/bpf-next/tools/dma/dma_map_benchmark.c`
- Purpose: userspace driver for debugfs DMA mapping benchmark ioctl.
- Important symbols: CLI options for threads/seconds/node/bits/direction/delay/granule/mode, `struct map_benchmark`, `DMA_MAP_BENCHMARK`, and printed latency statistics.
- Dependencies/integration: opens `/sys/kernel/debug/dma_map_benchmark`, populates the UAPI struct from `linux/map_benchmark.h`, and invokes a single ioctl.
- Risks/study notes: parameter validation is explicit and reflects kernel-side maxima. This is a thin wrapper, so the real semantics live in the kernel debugfs benchmark implementation.

## `sources/bpf-next/tools/firewire/Makefile`
- Purpose: builds and installs `nosy-dump`, linking against `popt`.
- Important symbols/config: `nosy-dump-version`, `CPPFLAGS` include driver headers, `LDLIBS = -lpopt`.
- Dependencies/integration: couples tool build to in-tree FireWire driver headers.
- Risks/study notes: old-style makefile, straightforward but assumes `popt` availability and GCC-like toolchain.

## `sources/bpf-next/tools/firewire/decode-fcp.c`
- Purpose: protocol-specific decoder for FireWire FCP/AV/C traffic captured by `nosy-dump`.
- Important symbols: AV/C name tables, `struct avc_opcode_info`, `decode_avc()`, `decode_fcp()`, CSR FCP address constants.
- Dependencies/integration: plugs into `nosy-dump` via `decode_fcp(struct link_transaction *t)` and uses packet structures from `nosy-dump.h`.
- Risks/study notes: decoding is intentionally partial; many opcodes just label names without field extraction. It is a specialized dissector layered on top of generic transaction reassembly.

## `sources/bpf-next/tools/firewire/list.h`
- Purpose: tiny intrusive doubly linked-list helper used by the FireWire tools.
- Important symbols: `struct list`, `list_init()`, `list_append()`, `list_remove()`, `list_for_each_entry`.
- Dependencies/integration: local alternative to kernel list macros, used by transaction/subaction queues in `nosy-dump.c`.
- Risks/study notes: no safety checks; callers must maintain list invariants manually. Macro style depends on GNU `typeof`.

## `sources/bpf-next/tools/firewire/nosy-dump.c`
- Purpose: main FireWire bus snoop/decoder tool for PCILynx “nosy” mode, supporting raw packet view, transaction reconstruction, and stats.
- Important symbols: CLI/options, `subaction_create()`, `link_transaction_lookup()`, `handle_request_packet()`, `handle_response_packet()`, `decode_link_packet()`, `print_packet()`, `print_stats()`.
- Dependencies/integration: depends on `nosy-user.h`, `nosy-dump.h`, `list.h`, `decode_fcp()`, `popt`, poll/termios/signal APIs, and the `/dev/nosy` ioctl interface.
- Risks/study notes: transaction tracking is stateful and assumes retry/ack patterns of IEEE-1394 transactions; comments note several “should”/error cases that are not enforced. Good study target for protocol reassembly and packet-field decoding from bit-packed link-layer formats.

## `sources/bpf-next/tools/firewire/nosy-dump.h`
- Purpose: shared wire-format and transaction-state declarations for `nosy-dump`.
- Important symbols: ACK helpers, `struct phy_packet`, `struct link_packet`, `struct subaction`, `struct link_transaction`, and `decode_fcp()` prototype.
- Dependencies/integration: consumed by both `nosy-dump.c` and `decode-fcp.c`; field bit layouts model raw snooped traffic.
- Risks/study notes: endian-sensitive bitfields and packed layouts are the main thing to scrutinize. This header is the local ABI for all decoding logic.

## `sources/bpf-next/tools/firmware/Makefile`
- Purpose: simple build rule for `ihex2fw`.
- Important symbols/config: `CFLAGS = -Wall -Wextra -g`, generic `%: %.c` rule.
- Dependencies/integration: standalone userspace tool build, no extra libraries.
- Risks/study notes: intentionally minimal; most interesting behavior is in the converter source.

## `sources/bpf-next/tools/firmware/ihex2fw.c`
- Purpose: converts Intel HEX firmware files into the kernel’s binary `ihex_binrec` representation.
- Important symbols: `struct ihex_binrec`, parsing helpers `nybble()`/`hex()`, `process_ihex()`, `file_record()`, `output_records()`, flags `sort_records`, `wide_records`, `include_jump`.
- Dependencies/integration: mmap-based input parsing, network-endian conversion for output fields, and optional output of start-address records. Intended for firmware blobs consumed by kernel firmware loaders.
- Risks/study notes: parser is line-oriented but tolerant of scanning for `:`; CRC, record-type, and length checks are explicit. Sorting and “wide record” modes alter output semantics, so consumers must match the chosen encoding expectations.
