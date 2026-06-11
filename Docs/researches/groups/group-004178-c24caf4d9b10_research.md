## `sources/bpf-next/rust/syn/ty.rs`
Defines Syn’s Rust type AST: `Type` is a `#[non_exhaustive]` sum over array, bare-fn, impl-trait, path, pointer, reference, tuple, trait object, macro, `Verbatim`, etc., with companion structs like `TypeArray`, `TypeBareFn`, `TypePath`, `Abi`, `BareFnArg`, and `ReturnType`. The `parsing` feature adds the core parser `ambig_ty`, plus context-sensitive entry points like `Type::without_plus`, `ReturnType::without_plus`, and specialized parsers for trait objects / impl traits; the `printing` feature mirrors this with `ToTokens` impls that preserve syntax details like tuple trailing commas and variadics. Dependencies are the rest of Syn’s AST/token modules (`path`, `generics`, `attr`, `parse`, `verbatim`) and `proc_macro2`/`quote`; this file is the type-language hub that downstream proc-macro tooling builds on. Main risks are parser ambiguity and subtle token-boundary behavior, especially around grouped types, `dyn`/`impl` bounds, `for<...>` lifetimes, and fallback to `Type::Verbatim`; study `ambig_ty`, `TypeTraitObject::parse_bounds`, and `parse_bare_fn_arg` first.

## `sources/bpf-next/rust/syn/verbatim.rs`
Provides `verbatim::between(begin, end)`, which reconstructs a `TokenStream` spanning two parse cursors in the same token buffer. It is used when Syn intentionally preserves uninterpreted syntax, especially across transparent `Delimiter::None` groups, and depends on `ParseStream`, `proc_macro2`, and internal buffer ordering helpers. Its integration role is to make `Type::Verbatim` and similar fallbacks lossless enough for re-emission. Risk is correctness around cursor bounds and invisible groups: it panics if the end lands inside a real delimited group, so callers must pass parser-consistent boundaries.

## `sources/bpf-next/rust/syn/whitespace.rs`
Implements `skip(&str) -> &str`, a small lexer helper that strips spaces plus non-doc comments while deliberately keeping doc comments (`///`, `//!`, `/**`, `/*!`) significant. It also recognizes nested block comments and Rust-specific Unicode whitespace marks via `is_whitespace`. This is low-level parsing support with no external dependencies beyond `str` primitives. Risks are all lexical edge cases: malformed unterminated block comments return the remaining slice, and doc-comment exceptions are policy encoded here, so any parser using it inherits those exact semantics.

## `sources/bpf-next/rust/uapi/lib.rs`
Crate root for generated Rust UAPI bindings: `#![no_std]`, broad lint suppressions for bindgen output, `#![feature(cfi_encoding)]`, and manual aliases for blocklisted kernel scalar types before `include!` of `uapi_generated.rs` from `OBJTREE`. It depends on build-time bindgen output and `pin_init::MaybeZeroable`, so the ABI surface is mostly external to this file. Integration-wise this is the stable Rust-side entry point for kernel/userspace UAPI constants, structs, and declarations. Risks are build-environment sensitivity (`OBJTREE`, generated file presence, rustc feature availability) and the fact that almost all safety/style checks are intentionally relaxed.

## `sources/bpf-next/rust/uapi/uapi_helper.h`
A bindgen aggregation header listing the UAPI headers that should become Rust bindings. It pulls in ioctl, DRM, binder, MDIO/MII, and ethtool headers, and its only real configuration rule is the “sorted alphabetically” maintenance convention. Integration-wise it defines the bindgen input surface for `rust/uapi`. Risk is ABI churn or accidental exposure changes whenever this include list is edited; study notes: this file controls scope more than behavior.

## `sources/bpf-next/samples/Kconfig`
Top-level Kconfig menu for kernel `samples/`, declaring many per-sample booleans/tristates, dependency gates, help text, and nested `source` includes for Rust and DAMON sample submenus. Important symbols are the `SAMPLE_*` options plus capability flags like `HAVE_SAMPLE_FTRACE_DIRECT`; build/install-sensitive samples often depend on `CC_CAN_LINK`, `HEADERS_INSTALL`, or `m`. Integration-wise this is the configuration switchboard that decides which sample code even enters Kbuild. Risk is dependency skew: several samples are userspace tools, some are modules only, and help text documents behavior assumptions that Makefiles rely on.

## `sources/bpf-next/samples/Makefile`
Dispatch Makefile mapping `CONFIG_SAMPLE_*` and related symbols to sample subdirectories via `obj-*` and `subdir-*`. It is purely build wiring: module-oriented samples use `obj-*`, standalone userspace directories use `subdir-*`, and some always-present directories like `vfio-mdev/` are unconditional. Integration role is to connect `samples/Kconfig` decisions into Kbuild traversal. Risk is config/build mismatch if Kconfig symbols or directory names drift.

## `sources/bpf-next/samples/acrn/Makefile`
Very small standalone build recipe for the ACRN VM sample: links `vm-sample` from `vm-sample.o` and `payload.o`, and builds `payload.o` with a linker script (`payload.ld`) from `guest16.o`. It depends directly on `CC`, `LD`, and local artifacts rather than Kbuild abstractions. Integration-wise it builds a userspace helper plus embedded guest payload image. Risk is minimal robustness: `clean` uses plain `rm`, and success assumes the payload/linker-script pieces exist and match the host toolchain.

## `sources/bpf-next/samples/acrn/vm-sample.c`
Userspace sample that opens `/dev/acrn_hsm`, creates a VM, maps 1 MiB of guest RAM, copies in `guest16`, sets BSP registers, creates an IOREQ client, starts the VM, and services simple port-IO requests until SIGINT. Key symbols are `ACRN_IOCTL_*`, the aligned `io_request_page`, `guest16[]`, and global `vmid`/`vcpu_num`/`hsm_fd`; dependencies are Linux ACRN UAPI structs from `<linux/acrn.h>` and POSIX memory/signal/ioctl APIs. Integration role is demonstrative control-plane code for running a minimal guest in a Service VM. Risks are sparse error handling, global mutable state, unchecked ioctl return values after startup, and simplistic IOREQ processing that only handles `ACRN_IOREQ_TYPE_PORTIO`.

## `sources/bpf-next/samples/auxdisplay/Makefile`
Single-line userspace build declaration: always build `cfag12864b-example`. It integrates the auxdisplay sample into the generic userspace sample build flow. Risk is negligible; it is just a target declaration.

## `sources/bpf-next/samples/auxdisplay/cfag12864b-example.c`
Userspace framebuffer sample for a CFAG12864B LCD, with a small pixel-buffer library (`set`, `unset`, `not`, `fill`, `clear`, `format`, `blit`) plus six interactive demo patterns. Important configuration is the panel geometry/packing macros (`WIDTH`, `HEIGHT`, `SIZE`, address/bit math) and the `mmap`-backed framebuffer model. It depends on a framebuffer device path passed by argv and standard POSIX file/memory APIs; integration role is purely demonstrative. Risks are global state, optional bounds checks disabled by default, and no synchronization with other framebuffer users.

## `sources/bpf-next/samples/binderfs/Makefile`
Declares the `binderfs_example` userspace binary and adds `-I usr/include` for headers. Integration role is straightforward: ensure the sample compiles against installed/generated kernel UAPI headers. Risk is low, mainly include-path dependence on the surrounding tree/build.

## `sources/bpf-next/samples/binderfs/binderfs_example.c`
Demonstrates binderfs lifecycle from userspace: unshare mount namespace, make `/` private, mount binderfs at `/dev/binderfs`, create a named binder device via `BINDER_CTL_ADD`, print major/minor/name, then unlink it. Key dependency is the Android binder/binderfs UAPI (`binderfs_device`, `BINDER_CTL_ADD`) plus mount/unshare syscalls. Integration role is a minimal end-to-end example of binderfs administration in an isolated namespace. Risks are root/namespace requirements, hard-coded mountpoint paths, and manual `memcpy` into `device.name` with no explicit terminator management beyond the zero-initialized struct.

## `sources/bpf-next/samples/bpf/Makefile`
The central build script for BPF samples: declares user programs, kernel/BPF object dependencies, libbpf/bpftool bootstrap rules, LLVM/BTF probing, `vmlinux.h` generation, skeleton generation, and separate compile pipelines for modern `.bpf.c` objects versus older sample `.c -> LLVM IR -> llc` flows. Important configuration includes `CLANG`, `LLC`, `BPF_EXTRA_CFLAGS`, `VMLINUX_BTF{,_PATHS}`, architecture-specific flag handling, and the linked-skeleton flow for `xdp_router_ipv4`. Dependencies span Kbuild, libbpf, bpftool, LLVM toolchain, pahole, selftest helper objects, generated syscall headers, and host kernel headers. Risks are high build fragility and environment sensitivity: tool availability, header install state, BTF support, cross-compile target setup, and mixed legacy/modern BPF build styles all matter.

## `sources/bpf-next/samples/bpf/asm_goto_workaround.h`
Compatibility shim for compiling kernel-flavored code with `clang --target=bpf`: undefines `asm_goto_output`, rewrites `asm_inline`, and even redefines `volatile(x...)` to an empty `volatile("")` form. It depends on `<linux/types.h>` to pick up the original macros. Integration role is to neutralize host-kernel compiler constructs that the BPF Clang path cannot digest. Risk is obvious: macro rewriting is intentionally invasive and can mask semantic issues; treat it as a build hack, not a general-purpose header.

## `sources/bpf-next/samples/bpf/bpf_insn.h`
Macro mini-library for constructing raw `struct bpf_insn` sequences in C, covering ALU, MOV, immediate loads, map-fd pseudo loads, memory ops, atomic ops, jumps, raw instructions, and exit. It depends on kernel BPF opcode macros/types defined elsewhere and is heavily used by manual-program examples like `sock_example.c` and `cookie_uid_helper_example.c`. Integration role is to let userspace samples generate verifier-ready instruction arrays without assembly or ELF objects. Risks are ABI correctness and readability: there is no safety layer, so wrong register/off/imm choices fail only at verifier/runtime.

## `sources/bpf-next/samples/bpf/cookie_uid_helper_example.c`
Userspace demo that manually assembles and loads a socket-filter BPF program using `bpf_insn.h`; the program records per-socket stats keyed by socket cookie and stores UID, packet count, and byte count in a hash map. Key pieces are `maps_create`, `prog_load`, `prog_attach_iptables`, the inline BPF instruction array using helpers like `BPF_FUNC_get_socket_cookie`/`get_socket_uid`, and two test modes: live traffic printing and a UDP `SO_COOKIE` validation path. Dependencies are libbpf low-level APIs, iptables pinned-object matching, socket syscalls, and the helper macros header. Risks are privileged/environment requirements, shelling out to iptables, narrow map key sizing assumptions, and manual instruction authoring that is harder to maintain than CO-RE/libbpf skeleton style.

## `sources/bpf-next/samples/bpf/cpustat_kern.c`
Tracepoint BPF program pair for `power/cpu_idle` and `power/cpu_frequency`, tracking per-CPU cstate and pstate durations in array maps. Important symbols are the fixed platform assumptions (`MAX_CPU=8`, `cpu_opps[]`, `MAX_*_ENTRIES`), the state/timestamp layout in `my_map`, and the duration maps `cstate_duration` and `pstate_duration`. It depends on power tracepoint formats and BPF helpers like `bpf_map_lookup_elem` and `bpf_ktime_get_ns`; integration role is the kernel-side collector for the matching userspace reporter. Main risk is hard-coded topology/frequency knowledge: it is tailored to a specific HiKey-like platform, so portability and correctness degrade quickly elsewhere.

## `sources/bpf-next/samples/bpf/cpustat_user.c`
Userspace companion for `cpustat_kern.c`: loads `*_kern.o`, attaches the first program, periodically reads `cstate_duration` and `pstate_duration`, and prints millisecond tables. It also injects synthetic idle/frequency events by changing CPU affinity and writing to `scaling_max_freq`, because otherwise long gaps in trace events skew statistics. Dependencies are libbpf, sysfs CPUFreq, scheduler affinity APIs, and the naming convention `argv[0]_kern.o`. Risks are platform specificity (`MAX_CPU=8`, hard-coded sysfs frequencies including a suspicious `"12000000"` string), only attaching one discovered program explicitly, and limited error checking on map reads.

## `sources/bpf-next/samples/bpf/do_hbm_test.sh`
Test harness for the Host Bandwidth Manager sample, parameterizing cgroup id, rate, qdisc/netem, congestion control, iperf3/netperf mode, ECN, stats, and debug. It mounts bpffs if needed, starts `./hbm`, moves the shell into a target cgroup, runs workload generators, aggregates throughput, optionally prints saved HBM stats files, and cleans up qdisc/BPF/netserver state. Dependencies are extensive: root privileges, cgroup v2 layout, bpffs, `hbm`, `iperf3` or `netperf`, `tc`, `sysctl`, and loopback/eth0 assumptions. Risks are shell fragility and environment coupling; several paths and interface names are hard-coded, and failure cleanup is best-effort.

## `sources/bpf-next/samples/bpf/fds_example.c`
CLI sample for pinning/getting BPF maps or programs by filesystem path and optionally exercising them. Important symbols are the mode/flag enums, `bpf_prog_create` (either minimal inline program or ELF-loaded object), `bpf_do_map`, and `bpf_do_prog` which attaches a retrieved program to a raw socket. Dependencies are libbpf low-level object APIs, bpffs object pin/get semantics, `open_raw_sock`, and the manual instruction helpers. Integration role is tutorial coverage for persistent BPF object FDs rather than performance or tracing. Risks are assert-heavy error handling and a minimal CLI parser that accepts only a narrow set of workflows.

## `sources/bpf-next/samples/bpf/gnu/stubs.h`
Dummy header to satisfy `/usr/include/features.h` when compiling with `clang --target=bpf`. It has no logic beyond existing at the expected include path. Integration role is build-environment patching for BPF-target Clang. Risk is only that it hides a libc/header assumption rather than fixing it structurally.

## `sources/bpf-next/samples/bpf/hash_func01.h`
Inline implementation of Paul Hsieh’s `SuperFastHash`, adapted for kernel/BPF-style types and full loop unrolling via Clang pragma. It depends on `__u16`/`__u32` type definitions and assumes direct unaligned-ish `get16bits` casts are acceptable in its consumers. Integration role is a reusable utility header for samples needing a cheap hash. Risks are endian/alignment sensitivity and verifier/codegen cost if used in constrained BPF contexts.

## `sources/bpf-next/samples/bpf/hbm.c`
Primary userspace controller for HBM: loads a cgroup-skb BPF object, creates/joins a cgroup, writes configuration into the shared `queue_stats` map, attaches and pins the link, optionally runs a work-conserving rate-adjustment loop, dumps stats files, and can stream `trace_pipe`. Important configuration is CLI parsing (`--no_cn`, `--edt`, `-r`, `-w`, `-s`, `-t`), the pinned path `/sys/fs/bpf/hbmN`, and the `hbm_queue_stats` map contract. Dependencies are libbpf, cgroup helper utilities, `hbm.h`, sysfs `eth0` stats, and tracefs. Risks are operational assumptions: single-NIC `eth0`, root/cgroup setup, global mutable flags, and a feedback controller whose rate math is heuristic rather than robustly validated.

## `sources/bpf-next/samples/bpf/hbm.h`
Shared data definitions for HBM user/kernel sides: `struct hbm_vqueue` for local queue state and `struct hbm_queue_stats` for tunables plus accounting counters. Fields like `rate`, `stats`, `loopback`, `no_cn`, `sum_credit`, and `returnValCount[4]` are the ABI between `hbm.c` and the kernel programs. Integration-wise this header is the contract both sides must keep layout-compatible. Risk is ABI drift: bitfields and integer sizes matter directly because BPF maps serialize these structs.

## `sources/bpf-next/samples/bpf/hbm_edt_kern.c`
EDT-based cgroup egress BPF program implementing HBM with virtual send timestamps instead of token credits. It looks up `queue_stats`, optionally bypasses loopback, derives packet metadata via `hbm_get_pkt_info`, updates per-cgroup local storage `queue_state` under `bpf_spin_lock`, sets `skb->tstamp`, and decides mark/drop/CWR behavior from future-send delay thresholds. Dependencies are all in `hbm_kern.h`: queue maps, helpers, thresholds, and stats updating. Risks are concurrency/latency tuning sensitivity and tight coupling to qdisc EDT semantics; incorrect threshold math directly changes packet loss/marking behavior.

## `sources/bpf-next/samples/bpf/hbm_kern.h`
Kernel-side shared HBM helper header: includes required UAPI/kernel networking headers, declares maps `queue_state` and `queue_stats`, defines thresholds/conversion macros, packet metadata struct `hbm_pkt_info`, packet parsing helpers, queue initializers, and `hbm_update_stats`. It is the implementation backbone for both `hbm_out_kern.c` and `hbm_edt_kern.c`. Dependencies include cgroup local storage, socket/tcp helper APIs, ECN helpers, and `hbm.h`. Risks are verifier-facing complexity and hidden assumptions: partial header parsing via `bpf_skb_load_bytes`, `skb->sk` availability, and rate math constants are all encoded here.

## `sources/bpf-next/samples/bpf/hbm_out_kern.c`
Credit-based cgroup egress HBM program: charges packet length against a per-cgroup virtual queue credit bucket, replenishes credits from elapsed time under a spinlock, optionally updates rate from `queue_stats`, then marks/drops/CWRs packets according to credit thresholds. It shares parsing/stats helpers with the EDT variant but uses `credit`/`lasttime` instead of `skb->tstamp`. Integration role is the default kernel-side enforcer driven by `hbm.c`. Risks are threshold tuning and rollback behavior (`credit` refund on drop), plus the usual dependence on transport metadata and ECN helper success.

## `sources/bpf-next/samples/bpf/ibumad_kern.c`
Tracepoint BPF collector for InfiniBand UMAD events, counting reads and writes by management class in two array maps. Important pieces are the manually mirrored `ib_umad_rw_args` tracepoint payload, handlers for `ib_umad_read_recv`, `ib_umad_read_send`, and `ib_umad_write`, and the fixed 256-entry class-indexed maps. Dependencies are tracepoint format stability and BPF map helpers. Risk is tight ABI coupling: if the tracepoint payload format changes, the mirrored struct becomes wrong.

## `sources/bpf-next/samples/bpf/ibumad_user.c`
Userspace companion that loads `ibumad_kern.o`, attaches all contained programs, periodically dumps nonzero class counts from `read_count` and `write_count`, and prints again on SIGINT/SIGTERM. Dependencies are libbpf, getopt, and the kernel-side naming/tracepoint layout. Integration role is straight reporting, one map for reads and one for writes. Risks are limited: no sorting, no reset behavior, and it assumes all programs in the object should be attached.

## `sources/bpf-next/samples/bpf/lathist_kern.c`
Two kprobe-based BPF programs measure time between `trace_preempt_off` and `trace_preempt_on`, bucketed logarithmically into `my_lat`; `my_map` stores per-CPU start timestamps. Important configuration is `MAX_CPU=4`, `MAX_ENTRIES=20`, and the local `log2`/`log2l` helpers. Dependencies are kprobe hook availability and BPF array maps. Risk is platform fit: CPU count is hard-coded, and the approach assumes those internal trace functions exist and are probeable.

## `sources/bpf-next/samples/bpf/lathist_user.c`
Loads/attaches the preemption-latency BPF object, reads the histogram map, and prints per-CPU ASCII distributions every five seconds. Key logic is `get_data`, `stars`, and `print_hist`. Dependencies are libbpf and the `my_lat` map layout from the kernel object. Risks are minimal but real: `MAX_CPU=4` must match the kernel side, and there is no explicit signal cleanup path beyond normal process exit.

## `sources/bpf-next/samples/bpf/lwt_len_hist.bpf.c`
Modern `.bpf.c` sample for lightweight tunnel hooks: records `log2(skb->len)` histogram buckets in a pinned per-CPU hash map `lwt_len_hist_map`. It uses `vmlinux.h`, `LIBBPF_PIN_BY_NAME`, and simple `bpf_map_lookup_elem`/`update_elem` logic inside `SEC("len_hist")`. Integration role is a CO-RE-friendly BPF datapath sample consumed by the matching shell/user tools. Risk is low; the main study point is the newer libbpf map declaration style.

## `sources/bpf-next/samples/bpf/lwt_len_hist.sh`
Shell harness that creates a network namespace and veth pair, attaches `lwt_len_hist.bpf.o` to a route with `encap bpf`, runs `netperf`, dumps trace output, invokes `./lwt_len_hist` to read the pinned histogram, then cleans up. Dependencies are root privileges, `ip`, `netperf/netserver`, bpffs pinned-map conventions, and kernel LWT-BPF support. Integration role is full end-to-end demo orchestration. Risks are hard-coded names/paths and broad cleanup commands like removing `/sys/fs/bpf/tc/globals/lwt_len_hist_map`.

## `sources/bpf-next/samples/bpf/lwt_len_hist_user.c`
Reads the pinned `lwt_len_hist_map`, sums per-CPU values per bucket, and prints an ASCII histogram. Important symbols are `bpf_num_possible_cpus()`, the fixed bpffs path, `MAX_INDEX`, and the `stars` formatter. Dependencies are libbpf low-level map APIs and the pinned-map lifecycle established by the shell script. Risks are VLA-sized stack allocation based on CPU count and reliance on the exact pinned path.

## `sources/bpf-next/samples/bpf/map_perf_test.bpf.c`
A battery of BPF syscall hooks used purely to stress different map types and operations: preallocated hash/percpu hash, kmalloc/no-prealloc maps, LRU variants including array-of-inner-LRU maps, LPM trie lookup, and repeated lookup loops. Important symbols are the many map declarations, `BPF_KSYSCALL` handlers keyed to syscalls like `getuid`, `connect`, `gettid`, and the `connect`-based test-case multiplexing using crafted IPv6 destination fields. Integration role is kernel-side workload generation for the perf user harness. Risks are benchmark fidelity and verifier complexity; this is intentionally synthetic and depends on exact syscall hooks and test encodings.

## `sources/bpf-next/samples/bpf/map_perf_test_user.c`
Userspace benchmark driver that loads/attaches all perf-test BPF programs, optionally resizes maps before load, pre-populates maps for some tests, fills the LPM trie, forks one worker per CPU, pins each to an affinity, then measures event/lookup rates by issuing syscalls. Important symbols are `enum test_type`, `test_flags`, `fixup_map`, `pre_test_lru_hash_lookup`, and the per-test syscall loops. Dependencies are libbpf, CPU affinity, process forking, and detailed knowledge of the kernel-side syscall/test-case contracts. Risks are benchmark noise and complexity: results depend on CPU topology, scheduler behavior, map size choices, and the synthetic user-to-BPF signaling scheme.

## `sources/bpf-next/samples/bpf/net_shared.h`
Tiny shared header with basic AF/ETH/IP/TC constants and endian-conversion macros for BPF-friendly builds. It exists to decouple some samples from libc or kernel header availability. Integration role is portability glue for networking samples. Risk is duplication drift versus canonical kernel headers.

## `sources/bpf-next/samples/bpf/offwaketime.bpf.c`
Profiles off-CPU blocked time by correlating a waker stack with a target stack: `waker` stores wakeup metadata, `oncpu` measures time until the task next runs, and `update_counts` aggregates microsecond deltas keyed by `{waker,target,wret,tret}` plus stack IDs. It depends on tracepoint/kprobe contexts, `stackmap`, `BPF_CORE_READ`, and several hash maps (`counts`, `start`, `wokeby`). Integration role is the kernel-side collector for folded stack-style offwaketime reporting. Risks are map pressure/collisions, task lifecycle races, and dependence on tracepoint payload/stack capture support.

## `sources/bpf-next/samples/bpf/offwaketime_user.c`
Loads the offwaketime BPF object, attaches all programs, optionally waits a user-supplied delay, then prints aggregated stacks by resolving stack IDs through `stackmap` and kernel symbols from `/proc/kallsyms`. Key logic is `print_stack`, `print_stacks`, and collision/error reporting for negative stack IDs. Dependencies are libbpf and `trace_helpers.h` symbol loading. Risks are output stability and stackmap collision handling; this is a reporting tool more than a hardened application.

## `sources/bpf-next/samples/bpf/parse_ldabs.c`
Legacy packet parser sample using classic direct packet access helpers (`load_byte`, `load_half`) to drop IPv4 UDP packets to port 9, ignoring fragments. Important pieces are `ip_is_fragment`, `DEFAULT_PKTGEN_UDP_PORT`, and the `SEC("ldabs")` hook. Dependencies are `bpf_legacy.h` plus basic IP/UDP header layouts. Study note: this is valuable mainly as a contrast with newer bounds-checked parsing styles; risk is readability and dependence on legacy helper idioms.

## `sources/bpf-next/samples/bpf/parse_simple.c`
Simpler BPF parser using raw pointer arithmetic plus one upfront length check to inspect Ethernet/IPv4/UDP headers and drop packets to port 9. It depends on kernel networking structs and `ip_is_fragment` from `<net/ip.h>`. Integration role is educational: demonstrate the verifier-friendly “single bounds check then typed access” pattern. Risk is that it only handles fixed-layout, non-VLAN, IPv4-without-options traffic.

## `sources/bpf-next/samples/bpf/parse_varlen.c`
More capable parser sample that handles stacked VLANs, IPv4/IPv6, IP-in-IP, IPv6-in-IPv6, TCP, and UDP, again dropping traffic related to port 9 or HTTP. Important helpers are `parse_ipv4`, `parse_ipv6`, `tcp`, `udp`, and repeated bounds checks as offsets advance. Dependencies are standard network headers and `ip_is_fragment`. Risk is partial protocol coverage: extension headers beyond the few explicit cases are ignored, and manual offset logic is easy to get wrong.

## `sources/bpf-next/samples/bpf/run_cookie_uid_helper_example.sh`
Wrapper script that mounts a temporary bpffs, runs `./per_socket_stats_example` with a pinned-program path and user option, and removes the iptables rule / unmounts on exit. Integration role is to simplify setup/cleanup for the cookie/UID helper sample. Risks are privilege requirements and the assumption that the pinned rule path and command line match the sample’s expectations.

## `sources/bpf-next/samples/bpf/sampleip_kern.c`
Perf-event BPF program that samples instruction pointers (`PT_REGS_IP`) and increments a hash-map counter per IP. Important symbols are `ip_map`, `MAX_IPS`, and `SEC("perf_event") do_sample`. Dependencies are perf event context layout and BPF helpers. Integration role is the minimal kernel-side collector for the instruction-pointer sampling userspace tool. Risk is map capacity saturation and lack of any filtering beyond sample source.

## `sources/bpf-next/samples/bpf/sampleip_user.c`
Userspace perf sampler: loads the BPF program, opens per-CPU software perf events at a requested frequency, attaches the program to each, sleeps for the requested duration, then sorts and prints sampled IPs with kernel symbol resolution and a crude kernel-vs-user split using `_text`. Dependencies are libbpf, perf syscalls, and `trace_helpers.h`. Risks are output ordering oddity (`qsort` ascending by count), symbol-resolution dependence, and perf setup failures on restricted systems.

## `sources/bpf-next/samples/bpf/sock_example.c`
Introductory userspace example that manually creates an array map and a raw socket-filter BPF program which increments per-protocol counters keyed by IPv4 `ip->protocol` on loopback traffic. Important pieces are the inline instruction sequence using `BPF_LD_ABS`, `BPF_FUNC_map_lookup_elem`, and atomic add, then attaching with `SO_ATTACH_BPF`. Dependencies are low-level libbpf syscalls, `bpf_insn.h`, `open_raw_sock`, and ping-generated traffic. Risk is that it is entirely manual/verifier-oriented code, so it is excellent for learning but brittle for modification.

## `sources/bpf-next/samples/bpf/sock_example.h`
Provides `open_raw_sock(const char *name)`, a helper that opens and binds a `PF_PACKET` raw socket to a named interface. It depends on interface index lookup and packet socket APIs. Integration role is shared boilerplate for many socket-filter examples. Risks are privilege requirements and minimal error propagation.

## `sources/bpf-next/samples/bpf/sockex1_kern.c`
Socket-filter BPF program that reads the IPv4 protocol byte for outgoing packets and accumulates total bytes per protocol in `my_map`. It uses legacy `load_byte` access and filters on `skb->pkt_type == PACKET_OUTGOING`. Integration role is the kernel side of a basic loopback traffic byte counter. Risk is narrow protocol parsing and dependence on legacy helper style.

## `sources/bpf-next/samples/bpf/sockex1_user.c`
Loads `sockex1_kern.o`, sets program type to `BPF_PROG_TYPE_SOCKET_FILTER`, attaches it to a raw loopback socket, generates ping traffic, and prints TCP/UDP/ICMP byte counters. Dependencies are libbpf and `open_raw_sock`. Integration role is a simple object-based version of the inline `sock_example.c` flow. Risk is assert-based handling and assumption that the first/only program is the intended one.

## `sources/bpf-next/samples/bpf/sockex2_kern.c`
More advanced socket-filter sample with a custom flow dissector that handles VLAN, IPv4/IPv6, GRE, IPIP, and nested encapsulation to derive a destination-address-based key. It stores `{packets, bytes}` per destination in `hash_map`, with helpers like `parse_ip`, `parse_ipv6`, and `flow_dissector`. Dependencies are legacy load helpers and many network header definitions. Risk is parser complexity: manual encapsulation walking is easy to break and only partially handles protocol variants.

## `sources/bpf-next/samples/bpf/sockex2_user.c`
Userspace companion that attaches `sockex2_kern.o`, generates loopback ping traffic, iterates `hash_map`, and prints bytes/packet counts per destination IP. Dependencies are libbpf and the map key/value ABI from the kernel side. Integration role is straightforward reporting. Risk is output assumptions: it treats keys as IPv4 addresses only, matching the kernel sample’s chosen hash key.

## `sources/bpf-next/samples/bpf/sockex3_kern.c`
Tail-call based packet parser sample: `main_prog` dispatches by ethertype into a `PROG_ARRAY`, with separate programs for VLAN, MPLS, IPv4, and IPv6, accumulating stats per full `flow_key_record`. Important symbols are `prog_array_init`, the per-CPU scratch `percpu_map`, `parse_eth_proto`, and `update_stats`. Dependencies are BPF tail calls, packet CB scratch space (`skb->cb[0]`), and legacy load helpers. Study note: this shows decomposition of a complex parser across multiple BPF programs; risks are tail-call limits and manual scratch-state discipline.

## `sources/bpf-next/samples/bpf/sockex3_user.c`
Loads the multi-program object, finds `main_prog`, attaches only that program to a raw socket, generates ping or `netperf`, and prints flow-key stats from `hash_map`. It depends on the kernel object’s internal naming (`main_prog`) and on tail-call map initialization having happened at load time. Integration role is a demonstration of multi-program socket filtering with richer keys. Risk is protocol interpretation simplification: userspace prints flow fields as IPv4 addresses/ports without validating actual address family.

## `sources/bpf-next/samples/bpf/spintest.bpf.c`
Stress-style tracing object that attaches kprobes to many spinlock-related symbols and some internal BPF map helpers, then exercises map update/delete and stack-id collection in each hit. The `PROG` macro defines identical handlers, and maps include a normal hash, percpu hash, and stack trace map. Integration role is to probe whether BPF map/spinlock paths behave correctly under heavy internal locking activity. Risks are probe volume, recursion sensitivity, and dependence on wildcard kprobe symbol availability.

## `sources/bpf-next/samples/bpf/spintest_user.c`
Loads the spintest object, attaches all programs, periodically walks `my_map` to print probed function symbols, then clears the map and repeats. Dependencies are libbpf and `trace_helpers.h` kallsyms resolution. Integration role is lightweight observability for the spintest kernel probes. Risk is map iteration/delete races against ongoing probe updates and an arbitrary fixed `links[20]` capacity.

## `sources/bpf-next/samples/bpf/syscall_nrs.c`
Kbuild helper source that emits syscall number macros through `DEFINE`/`COMMENT` into generated assembly-derived headers, covering `write`, `read`, and one of `mmap2`/`mmap`. It depends on `<linux/kbuild.h>` generation macros and UAPI syscall numbers. Integration role is build-time generation of `syscall_nrs.h`, later used by some BPF samples. Risk is low; its only sensitivity is architecture-specific syscall availability.

## `sources/bpf-next/samples/bpf/syscall_tp_kern.c`
Tracepoint BPF object for syscall open/openat/openat2 entry and exit events, counting hits in single-element array maps `enter_open_map` and `exit_open_map`. Important details are the manually mirrored tracepoint argument structs and the `#if !defined(__aarch64__)` exclusions for old `open` hooks. Integration role is a minimal correctness test for tracepoint attachment. Risk is ABI coupling to tracepoint payloads and architecture-conditional coverage.

## `sources/bpf-next/samples/bpf/syscall_tp_user.c`
Test driver that can load multiple copies of the syscall-tracepoint object, attach all programs from each, trigger one `open`, then verify and reset both count maps for each instance. Important symbols are `verify_map`, dynamic `links` allocation sized from discovered program count, and the `-i` test-instance loop. Dependencies are libbpf and the kernel object naming conventions. Risks are modest: it assumes every program in the object should be attached and does not deeply validate per-hook counts beyond nonzero.

## `sources/bpf-next/samples/bpf/task_fd_query_kern.c`
Minimal BPF object with one kprobe on `blk_mq_start_request` and one kretprobe on `__blk_account_io_done`, both returning 0 and exporting GPL/version metadata. Its role is likely to provide attachable probe FDs for task-fd-query-style demonstrations elsewhere, but this file itself contains no logic beyond empty hooks. Dependencies are basic tracing headers and probe symbols. Study note: the value here is the attachment metadata, not computation; risk is only symbol availability across kernels.
