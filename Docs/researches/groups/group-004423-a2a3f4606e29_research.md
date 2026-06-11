## `sources/bpf-next/tools/include/uapi/linux/nsfs.h`
- Purpose: UAPI for namespace filesystem operations; defines `ioctl` numbers, stable struct layouts, namespace type/ID enums, and mount-namespace traversal/query ABI.
- Important symbols: `NS_GET_*` ioctls for parent/userns/type/UID/PID translation; `NS_MNT_GET_{INFO,NEXT,PREV}`; `NS_GET_MNTNS_ID` and generic `NS_GET_ID`; versioned structs `mnt_ns_info`, `nsfs_file_handle`, `ns_id_req`.
- Dependencies: `<linux/ioctl.h>` for `_IO/_IOR`, `<linux/types.h>` for fixed-width ABI fields.
- Integration role: consumed by userspace tools that introspect namespace FDs or implement new `statns(2)`/`listns(2)`-style interfaces without depending on kernel-private definitions.
- Risks: ABI consumers must set `size` correctly for versioned structs; enum values intentionally mirror `CLONE_NEW*` bit positions; `__KERNEL__`-guarded members are not for userspace.
- Study notes: `init_ns_ino` and `init_ns_id` provide stable identifiers for initial namespaces; `LISTNS_CURRENT_USER` is a sentinel, not an actual namespace ID.

## `sources/bpf-next/tools/include/uapi/linux/perf_event.h`
- Purpose: primary perf UAPI header; defines event types, sampling formats, record layouts, mmap page ABI, ioctl commands, and `perf_event_attr`.
- Important symbols: `enum perf_type_id`, `perf_hw_id`, `perf_sw_ids`, `perf_event_sample_format`, branch sampling enums, `PERF_ATTR_SIZE_VER*`, `struct perf_event_attr`, `struct perf_event_mmap_page`, `enum perf_event_type`, `union perf_mem_data_src`, `struct perf_branch_entry`.
- Dependencies: `<linux/types.h>`, `<linux/ioctl.h>`, `<asm/byteorder.h>`; endian guards shape packed unions/bitfields.
- Integration role: contract between kernel perf subsystem and tools/perf, BPF/perf integrations, profilers, tracers, and record parsers.
- Risks: heavy ABI surface with versioned struct growth; bitfields and endianness-sensitive unions require exact compiler/view assumptions; `PERF_SAMPLE_RAW` is explicitly non-stable payload content.
- Study notes: `sample_id_all` appends identity fields to many record types for backward-compatible parsing; `perf_event_mmap_page` includes lockless userspace read protocol comments that are effectively part of the ABI.

## `sources/bpf-next/tools/include/uapi/linux/pkt_cls.h`
- Purpose: traffic-control classifier/action UAPI for tc filters, action attributes, and classifier-specific configuration payloads.
- Important symbols: action result codes `TC_ACT_*`, extended actions `TC_ACT_JUMP`/`TC_ACT_GOTO_CHAIN`, `struct tc_police`, classifier attribute enums for `u32`, `route4`, `fw`, `flow`, `basic`, `cgroup`, `bpf`, `flower`, `matchall`, ematch structs and flags.
- Dependencies: `<linux/types.h>`, `<linux/pkt_sched.h>`; `tc_gen` macro expands common action fields.
- Integration role: used by rtnetlink `RTM_NEWTFILTER`/`RTM_NEWACTION` payload construction and decoding in tc/iproute2-style tooling.
- Risks: many enums are netlink attribute IDs, so ordering matters; flexible-array structs (`tc_u32_sel`, `tc_u32_pcnt`) require careful length accounting; flower encap options are nested and easy to misparse.
- Study notes: this file pairs with `rtnetlink.h` control messages and `pkt_sched.h` queueing definitions; BPF classifier/action parts reuse tc action conventions.

## `sources/bpf-next/tools/include/uapi/linux/pkt_sched.h`
- Purpose: traffic-control scheduler/qdisc/class UAPI covering queue statistics, handles, rate specs, and per-qdisc configuration/xstats structs.
- Important symbols: handle helpers `TC_H_*`, `struct tc_stats`, `tc_ratespec`, `tc_sizespec`, many `TCA_*` enums and per-qdisc structs for FIFO, TBF, SFQ, RED/GRED/CHOKE, HTB, HFSC, NETEM, MQPRIO, SFB, CODEL/FQ_CODEL/FQ, HHF, PIE, CBS, ETF, CAKE, TAPRIO.
- Dependencies: `<linux/types.h>` only; designed to be embedded in rtnetlink attributes.
- Integration role: netlink ABI for qdisc/class management, queue discipline stats collection, and hardware-offload policy negotiation from userspace.
- Risks: many fixed-point or units-sensitive fields (`usec`, `nsec`, bytes, packets, rates) are easy to misuse; enum ordering is ABI; typoed macros like `__TC_MQPRIO_MODE_MAX`/`SHAPER_MAX` reflect historical interface shape.
- Study notes: read alongside `pkt_cls.h` and `rtnetlink.h`; several newer schedulers expose nested stats trees rather than single flat structs.

## `sources/bpf-next/tools/include/uapi/linux/prctl.h`
- Purpose: numeric command/flag definitions for `prctl(2)` plus related ABI structs.
- Important symbols: broad `PR_SET_*`/`PR_GET_*` command space, `struct prctl_mm_map`, security and architecture controls (`NO_NEW_PRIVS`, speculation, PAC, MTE, SVE/SME, RISC-V vector/icache, PPC DEXCR, shadow stack, futex hash).
- Dependencies: `<linux/types.h>`.
- Integration role: shared syscall ABI used by libc wrappers and low-level tools that configure process behavior, security, architecture extensions, or checkpoint/restore state.
- Risks: command numbers are append-only and architecture-conditional semantics vary; some constants are intentionally reserved or obsolete but must not be reused; flags frequently combine bitmasks with sub-ops.
- Study notes: this header is definition-only; actual availability depends on kernel config and architecture, so code must handle `EINVAL`/`ENOTSUPP` at runtime.

## `sources/bpf-next/tools/include/uapi/linux/rtnetlink.h`
- Purpose: core rtnetlink UAPI defining message types, route/link/tc message headers, route attributes, nexthop structures, and multicast groups.
- Important symbols: `RTM_*` message enum, `struct rtattr` and `RTA_*` helpers, `struct rtmsg`, route types/protocols/scopes/flags, `struct rtnexthop` and `RTNH_*`, `struct ifinfomsg`, `struct tcmsg`, `TCA_*`, `rtnetlink_groups`.
- Dependencies: `<linux/netlink.h>`, `<linux/if_link.h>`, `<linux/if_addr.h>`, `<linux/neighbour.h>`.
- Integration role: foundational ABI for route, address, neighbor, traffic-control, and link management via netlink sockets.
- Risks: parsing relies on length/alignment macros; same header serves many families, so field meaning is message-type-dependent; tc attributes here are only the outer envelope and need `pkt_sched.h`/`pkt_cls.h`.
- Study notes: `TCM_IFINDEX_MAGIC_BLOCK` is the shared-block tc control escape hatch; user/group constants exist in both legacy bitmap and enum form for compatibility.

## `sources/bpf-next/tools/include/uapi/linux/seccomp.h`
- Purpose: seccomp syscall/prctl UAPI, filter return encodings, userspace notification structs, and notification ioctls.
- Important symbols: `SECCOMP_MODE_*`, `SECCOMP_SET_MODE_*`, filter flags, ordered action values `SECCOMP_RET_*`, `struct seccomp_data`, `seccomp_notif{,_resp,_addfd,_sizes}`, `SECCOMP_IOCTL_NOTIF_*`.
- Dependencies: `<linux/compiler.h>`, `<linux/types.h>` and ioctl macros via included headers in consumers.
- Integration role: consumed by sandboxes, container runtimes, syscall supervisors, and tooling that brokers `SECCOMP_RET_USER_NOTIF`.
- Risks: action ordering is semantic, not cosmetic; notification continue path has explicit TOCTOU caveats and is not a security-policy primitive; struct sizes matter for `GET_NOTIF_SIZES`.
- Study notes: lower 16 bits of return values carry auxiliary data; the file documents precedence rules when stacking user notification and ptrace-like tracing filters.

## `sources/bpf-next/tools/include/uapi/linux/seg6.h`
- Purpose: UAPI for SRv6 Segment Routing Header wire-format helpers.
- Important symbols: `struct ipv6_sr_hdr`, SRH flag bits `SR6_FLAG1_*`, TLV type IDs `SR6_TLV_*`, `sr_has_hmac`, `struct sr6_tlv`.
- Dependencies: `<linux/types.h>`, `<linux/in6.h>` for `struct in6_addr`.
- Integration role: shared format definitions for route encapsulation/control-plane tools handling SRH construction or parsing.
- Risks: flexible arrays mean caller computes actual header length; `first_segment` comment notes semantic alias to SRH `last_entry`, which can confuse readers.
- Study notes: small, wire-format-focused header; local processing behaviors are in `seg6_local.h`.

## `sources/bpf-next/tools/include/uapi/linux/seg6_local.h`
- Purpose: UAPI for SRv6 local processing attributes and action identifiers used in netlink configuration.
- Important symbols: `SEG6_LOCAL_*` attribute enum, `SEG6_LOCAL_ACTION_*` action IDs (`END`, `END_X`, `END_DT6`, `END_BPF`, etc.), nested BPF attributes `SEG6_LOCAL_BPF_PROG*`.
- Dependencies: `<linux/seg6.h>`.
- Integration role: paired with rtnetlink route encap attributes to configure SRv6 local endpoints and BPF-assisted behaviors.
- Risks: action IDs are ABI; interpreting which ancillary attributes are legal depends on action type, but that validation is not expressed here.
- Study notes: useful mental split is “SRH wire format” in `seg6.h` versus “netlink-configured endpoint behavior” here.

## `sources/bpf-next/tools/include/uapi/linux/stat.h`
- Purpose: userspace ABI for file mode bits and the `statx(2)` extended metadata structure.
- Important symbols: classic `S_IF*`, `S_IS*`, permission bits, `struct statx_timestamp`, `struct statx`, `STATX_*` request/result bits, `STATX_ATTR_*`.
- Dependencies: `<linux/types.h>`.
- Integration role: lets tools use Linux-specific `statx` features such as birth time, mount ID, DIO alignment, subvolume ID, and atomic write constraints.
- Risks: fields are capability-gated by `stx_mask`; `STATX_ALL` is deprecated compatibility shorthand; struct contains reserved space for forward ABI growth and must not be assumed fully initialized outside mask bits.
- Study notes: file carefully distinguishes requested vs actually returned fields; `STATX_BASIC_STATS` mirrors legacy `stat`.

## `sources/bpf-next/tools/include/uapi/linux/stddef.h`
- Purpose: kernel UAPI convenience macros for inline, grouped structs, flexible arrays, counted-by annotations, and `__kernel_nonstring`.
- Important symbols: `__always_inline`, `__struct_group`, `__DECLARE_FLEX_ARRAY`, empty `__counted_by*` fallbacks.
- Dependencies: none beyond preprocessor environment.
- Integration role: allows exported headers to use modern kernel struct-pattern macros while remaining consumable by userspace and C++.
- Risks: C and C++ behavior diverges, especially flexible arrays and anonymous tagged structs; macros affect layout-generation and should not be “simplified” casually in ABI structs.
- Study notes: this is compatibility glue, not libc `stddef.h`; useful for understanding odd anonymous union/struct patterns in newer headers.

## `sources/bpf-next/tools/include/uapi/linux/taskstats.h`
- Purpose: netlink ABI for per-task accounting and delay statistics returned on demand or at task exit.
- Important symbols: `TASKSTATS_VERSION 17`, `TS_COMM_LEN`, large append-only `struct taskstats`, generic-netlink command/type/attribute enums, `TASKSTATS_GENL_NAME`.
- Dependencies: `<linux/types.h>`, `<linux/time_types.h>`.
- Integration role: consumed by accounting/observability tools via generic netlink to retrieve task or thread-group execution, I/O, delay, and binary identity stats.
- Risks: struct is versioned by append-only growth and alignment comments must be respected; many counters are only meaningful if delay accounting is enabled; time units vary (`usec`, `nsec`, seconds).
- Study notes: comments annotate version cut points, which helps explain sparse historical field grouping; `TASKSTATS_TYPE_AGGR_*` wrap ID plus stats.

## `sources/bpf-next/tools/include/uapi/linux/tc_act/tc_bpf.h`
- Purpose: tc action-specific UAPI for BPF actions.
- Important symbols: `struct tc_act_bpf` using `tc_gen`; action attribute enum `TCA_ACT_BPF_*` for timing, parms, ops blob, FD, name, tag, ID.
- Dependencies: `<linux/pkt_cls.h>`.
- Integration role: used when attaching BPF-based tc actions through rtnetlink action messages.
- Risks: shares conventions with classifier BPF attributes but is a distinct ABI namespace; userspace must not confuse action and classifier enums.
- Study notes: intentionally thin wrapper because most common fields come from generic tc action infrastructure.

## `sources/bpf-next/tools/include/uapi/linux/tcp.h`
- Purpose: Linux TCP UAPI covering wire header layout, socket options, repair APIs, `TCP_INFO`, MD5 signatures, zerocopy receive, and netlink-exported stats attrs.
- Important symbols: `struct tcphdr`, `tcp_flag_word`, `TCP_FLAG_*`, many `TCP_*` sockopts, repair structs, `enum tcp_ca_state`, large `struct tcp_info`, `struct tcp_md5sig`, `tcp_zerocopy_receive`.
- Dependencies: `<asm/byteorder.h>`, `<linux/socket.h>`, `<linux/types.h>`.
- Integration role: used by applications, tracing tools, and networking stacks in userspace for configuration, introspection, and packet/header parsing.
- Risks: `struct tcphdr` bitfields are endian-dependent; `tcp_info` grows over time so consumers should size-check via sockopt length; some sockopts are expert-only and can disrupt protocol invariants (`TCP_REPAIR*`).
- Study notes: this header mixes wire-format definitions and socket-control ABI; `TCP_NLA_*` is for ancillary/netlink stats, not sockopt IDs.

## `sources/bpf-next/tools/include/uapi/linux/tls.h`
- Purpose: kTLS UAPI for configuring TLS offload/record processing on sockets.
- Important symbols: `TLS_TX`, `TLS_RX`, TLS version macros, AES-GCM-128 cipher constants, `TLS_SET_RECORD_TYPE`, `TLS_GET_RECORD_TYPE`, `struct tls_crypto_info`, `struct tls12_crypto_info_aes_gcm_128`.
- Dependencies: `<linux/types.h>`.
- Integration role: userspace sets crypto material on a TCP socket so kernel can handle TLS records in transmit/receive path.
- Risks: ABI is version/cipher-specific; struct contents are raw keying material with exact sizes; only TLS 1.2 AES-GCM-128 is visible in this subset.
- Study notes: minimal header, but semantically security-sensitive because applications pass live session keys.

## `sources/bpf-next/tools/include/uapi/linux/types.h`
- Purpose: exported fixed-width Linux type aliases plus endian-tagged integral types for userspace-visible headers.
- Important symbols: `__le16/__be16/__le32/__be32/__le64/__be64`, checksums `__sum16/__wsum`, aligned 64-bit aliases.
- Dependencies: `<asm-generic/int-ll64.h>`.
- Integration role: foundational type layer for nearly every UAPI header in this subset.
- Risks: `__bitwise` is annotation-only in userspace; it does not enforce endian correctness without extra tooling.
- Study notes: small but central; many ABI structs rely on `__aligned_u64` to preserve 32/64-bit compatibility.

## `sources/bpf-next/tools/include/uapi/linux/userfaultfd.h`
- Purpose: full userspace ABI for `userfaultfd(2)` including API negotiation, features, event message layout, and range-management ioctls.
- Important symbols: `UFFD_API`, feature and ioctl bitmasks, ioctl command numbers `UFFDIO_*`, `struct uffd_msg`, `uffdio_api/register/range/copy/zeropage/writeprotect/continue/poison/move`, `UFFD_USER_MODE_ONLY`.
- Dependencies: `<linux/types.h>`; ioctl helpers assumed via consumer includes.
- Integration role: enables userspace pagers, live migration, postcopy, memory tracking, and advanced VM tooling to service faults from user space.
- Risks: comments note some historical `_IOR/_IOW` direction quirks; many operations are negotiated by feature bits and range ioctls masks; packed event struct and mode flags are ABI-critical.
- Study notes: this file is unusually self-documenting and effectively specifies protocol/state machine expectations between userspace and kernel.

## `sources/bpf-next/tools/include/vdso/bits.h`
- Purpose: small VDSO-side bit helper macros.
- Important symbols: `BIT(nr)`, `BIT_ULL(nr)`.
- Dependencies: `<vdso/const.h>` for `UL/ULL`.
- Integration role: lightweight constant-generation utility for VDSO code that cannot depend on the full kernel macro stack.
- Risks: shift width correctness depends on using the right macro variant.
- Study notes: intentionally minimal wrapper to avoid pulling larger headers into VDSO builds.

## `sources/bpf-next/tools/include/vdso/const.h`
- Purpose: VDSO constant wrappers exposing unsigned literal macros.
- Important symbols: `UL(x)`, `ULL(x)` mapping to `_UL/_ULL`.
- Dependencies: `<uapi/linux/const.h>`.
- Integration role: bridges generic UAPI constant helpers into VDSO-local include namespace.
- Risks: no logic here; correctness depends on upstream `const.h`.
- Study notes: read as part of the tiny VDSO portability layer.

## `sources/bpf-next/tools/include/vdso/unaligned.h`
- Purpose: safe unaligned load/store helpers for VDSO code using `memcpy` instead of aliasing-unsafe casts.
- Important symbols: `__get_unaligned_t(type, ptr)`, `__put_unaligned_t(type, val, ptr)`.
- Dependencies: `<linux/compiler_types.h>` for `__unqual_scalar_typeof`, `__always_unused`.
- Integration role: allows VDSO code to access packed or unaligned data without UB and without relying on kernel-only helpers.
- Risks: macro-heavy and type-sensitive; requires compiler builtins support; comments indicate sanitiser considerations.
- Study notes: good example of kernel style for “portable, optimizer-friendly, UB-avoiding” unaligned access.

## `sources/bpf-next/tools/kvm/kvm_stat/Makefile`
- Purpose: build/install rules for the `kvm_stat` manpage and script installation.
- Important symbols/config: includes shared tool make fragments; `MAN1=kvm_stat.1`; `A2X` discovery via `get-executable`; targets `man`, `install-man`, `install-tools`, `install`.
- Dependencies: `../../scripts/Makefile.include`, `../../scripts/utilities.mak`, external `a2x`/asciidoc, `install`.
- Integration role: packaging layer for the `tools/kvm/kvm_stat` utility rather than code compilation.
- Risks: build fails hard if `a2x` is absent; `install-tools` copies a file named `kvm_stat` and expects `$(TARGET)` to be meaningful from outer context.
- Study notes: this Makefile only generates docs and installs an existing executable/script.

## `sources/bpf-next/tools/laptop/dslm/Makefile`
- Purpose: minimal build wrapper for the `dslm` utility.
- Important symbols/config: `CC := $(CROSS_COMPILE)gcc`, `CFLAGS := -I../../usr/include`, `PROGS := dslm`.
- Dependencies: plain GCC toolchain and generated kernel userspace headers.
- Integration role: standalone helper under `tools/laptop`.
- Risks: no pattern rule shown, so default built-in make rules are relied on; sparse flags mean no warning policy or install target.
- Study notes: intentionally simple, reflecting age/utility status of the program.

## `sources/bpf-next/tools/laptop/dslm/dslm.c`
- Purpose: “Disk Sleep Monitor” that polls ATA power mode and reports active/sleep/unknown residency.
- Important symbols: global `endit`, `check_powermode()` using `HDIO_DRIVE_CMD` with `WIN_CHECKPOWERMODE1/2`, `measure()` main loop, `ender()` signal handler.
- Dependencies: standard libc/syscalls plus `<linux/hdreg.h>` ATA ioctl ABI.
- Integration role: direct userspace diagnostic tool for legacy spinning disks.
- Risks: `open()` error check is wrong because fd `0` is treated as failure; signal handler writes non-atomic global; `myctime()` mutates `ctime()` static buffer; polling every second is coarse and ATA-specific.
- Study notes: code is intentionally simple and mostly lifted from `hdparm`; useful as a small example of ioctl-based drive power-state probing.

## `sources/bpf-next/tools/laptop/freefall/Makefile`
- Purpose: build/install rules for the `freefall` daemon.
- Important symbols/config: generic `%: %.c` compile rule, `PREFIX/SBINDIR`, `install` target using `-D`.
- Dependencies: system compiler/linker; no special include path.
- Integration role: packages a laptop protection daemon into `sbin`.
- Risks: no explicit warning flags or feature test macros; compile environment fully inherited from caller.
- Study notes: straightforward single-binary utility Makefile.

## `sources/bpf-next/tools/laptop/freefall/freefall.c`
- Purpose: daemon that listens on `/dev/freefall` and parks disk heads / toggles LED during free-fall events on supported laptops.
- Important symbols: `set_unload_heads_path()`, `valid_disk()`, `write_int()`, `set_led()`, `protect()`, `ignore_me()` SIGALRM handler, daemonized main loop reading event counts.
- Dependencies: sysfs `/sys/block/.../device/unload_heads`, optional LED path `/sys/class/leds/hp::hddprotect/brightness`, `/dev/freefall`, realtime scheduling APIs, syslog.
- Integration role: userspace companion to kernel freefall sensor support and HDD protection hooks.
- Risks: uses `strncpy` without explicit terminator for `device_path`; `signal` handlers call non-async-signal-safe functions (`protect`, `set_led`); `if (1 || on_ac() || lid_open())` hardwires the short alarm path; assumes legacy HDD unload-heads sysfs ABI.
- Study notes: this is policy-heavy userspace, not generic library code; the stubbed `on_ac()`/`lid_open()` indicate incomplete hardware-policy logic.

## `sources/bpf-next/tools/leds/Makefile`
- Purpose: build two LED utilities.
- Important symbols/config: `CFLAGS = -Wall -Wextra -g -I../../include/uapi`, targets `uledmon` and `led_hw_brightness_mon`.
- Dependencies: compiler and exported UAPI headers.
- Integration role: local tooling around the LED userspace ABI.
- Risks: simple `%: %.c` rule compiles each binary from a single source only; no install target.
- Study notes: good sign these tools are intended mainly for development/testing.

## `sources/bpf-next/tools/leds/get_led_device_info.sh`
- Purpose: inspect a LED class device and validate its naming against `include/dt-bindings/leds/common.h`.
- Important symbols/config: optional override of `led_common_defs_path`; bus/type heuristics for USB/input/OF devices; section parsing of LED name into `devicename:color:function`; helper printers `print_msg_ok/failed`.
- Dependencies: shell utilities `realpath`, `awk`, `sed`, `grep`, `cut`, `readlink`, sysfs layout under `/sys/class/leds`.
- Integration role: developer diagnostic/QA script for LED device metadata and naming conventions.
- Risks: extensive unquoted shell expansions invite breakage on spaces/special chars; logic depends on specific sysfs topology; many branches assume certain files always exist.
- Study notes: script mixes hardware introspection and naming-policy enforcement; output is meant for humans, not stable machine parsing.

## `sources/bpf-next/tools/leds/led_hw_brightness_mon.c`
- Purpose: monitor `brightness_hw_changed` sysfs notifications and print timestamped brightness changes caused by hardware/firmware.
- Important symbols: path build from `LED_MAX_NAME_SIZE`, `poll(POLLPRI)`, initial dummy `read()` to clear prior state, `clock_gettime(CLOCK_MONOTONIC)`.
- Dependencies: `<linux/uleds.h>` for LED name sizing; sysfs file `/sys/class/leds/<name>/brightness_hw_changed`.
- Integration role: debug tool for LED drivers exposing hardware-origin brightness events.
- Risks: `snprintf` size argument uses `LED_MAX_NAME_SIZE` instead of full buffer size, so long names could truncate more than intended; error messages print `ret` instead of `errno`; read failure exits without diagnostic.
- Study notes: sysfs `POLLPRI` notification pattern is the main API behavior being exercised.

## `sources/bpf-next/tools/leds/uledmon.c`
- Purpose: create a userspace LED device via `/dev/uleds` and print brightness changes written by the kernel/userspace.
- Important symbols: `struct uleds_user_dev`, `strncpy` into `name`, `max_brightness = 100`, blocking `read()` loop with monotonic timestamps.
- Dependencies: `<linux/uleds.h>` and `/dev/uleds`.
- Integration role: simple exerciser for the userspace LED class device ABI.
- Risks: `strncpy` may leave `name` unterminated if argument is exactly max length; infinite loop has no signal handling or cleanup path.
- Study notes: minimal test harness; useful for validating LED trigger interactions.

## `sources/bpf-next/tools/lib/api/Makefile`
- Purpose: build/install static `libapi.a` and its public headers.
- Important symbols/config: derives `srctree`, builds `libapi-in.o` via sub-make, archives into `$(OUTPUT)libapi.a`, installs headers under `include/api`, `WERROR` default, `-fPIC`, large-file flags.
- Dependencies: shared tool build infrastructure under `tools/build` and `tools/scripts`.
- Integration role: common utility library for other tools in the tree.
- Risks: `clean` uses `find ... | xargs rm`, which can misbehave on unusual filenames; build behavior depends heavily on included shared make fragments and caller-set vars like `OUTPUT`, `DEBUG`, `LP64`.
- Study notes: library is static-only here; header installation layout mirrors source subdirs (`fd/`, `fs/`).

## `sources/bpf-next/tools/lib/api/cpu.c`
- Purpose: query maximum CPU frequency from sysfs.
- Important symbols: `cpu__get_max_freq()`, reads `devices/system/cpu/online` into an `int cpu`, then reads `cpuinfo_max_freq`.
- Dependencies: `fs/fs.h` sysfs helpers, `PATH_MAX`, `snprintf`.
- Integration role: small libapi helper for tools needing a CPU max-frequency baseline.
- Risks: parsing `devices/system/cpu/online` as a single integer is simplistic because sysfs often exposes ranges like `0-7`; result may be wrong or fail on multi-CPU formats.
- Study notes: likely assumes helper semantics or environment that does not hold universally; worth validating against real sysfs content.

## `sources/bpf-next/tools/lib/api/cpu.h`
- Purpose: public declaration for CPU frequency helper.
- Important symbols: `int cpu__get_max_freq(unsigned long long *freq);`
- Dependencies: none.
- Integration role: exported libapi header.
- Risks: API contract does not document units; callers must infer from sysfs (`kHz` on typical systems).
- Study notes: paired only with `cpu.c` in this subset.

## `sources/bpf-next/tools/lib/api/debug-internal.h`
- Purpose: internal logging macros for libapi with configurable print backends.
- Important symbols: `__pr(func, fmt, ...)`, extern hooks `__pr_warn/__pr_info/__pr_debug`, convenience macros `pr_warn/info/debug`.
- Dependencies: `debug.h`.
- Integration role: shared internal diagnostics layer across libapi sources.
- Risks: macros prepend `"libapi: "` unconditionally and evaluate format args only if function pointer is non-null; not exported API.
- Study notes: thin indirection layer; actual defaults live in `debug.c`.

## `sources/bpf-next/tools/lib/api/debug.c`
- Purpose: define default libapi logging sinks and setter.
- Important symbols: `__base_pr()` using `vfprintf(stderr, ...)`, global function pointers, `libapi_set_print()`.
- Dependencies: stdio/stdarg and internal debug headers.
- Integration role: allows embedding tools to redirect libapi warn/info/debug output.
- Risks: no thread-safety around updating global callbacks; `__pr_debug` defaults to null, unlike warn/info.
- Study notes: deliberate minimalism; consumers opt in to debug printing by setting the callback.

## `sources/bpf-next/tools/lib/api/debug.h`
- Purpose: public logging callback typedef and setter declaration.
- Important symbols: `typedef int (*libapi_print_fn_t)(const char *, ...);`, `libapi_set_print(...)`.
- Dependencies: none.
- Integration role: exported customization point for libapi logging.
- Risks: varargs callback signature means wrappers must be true `printf`-style functions.
- Study notes: does not expose the internal `pr_*` macros, only configuration.

## `sources/bpf-next/tools/lib/api/fd/array.c`
- Purpose: dynamic `pollfd` array management helpers with parallel per-entry metadata.
- Important symbols: `fdarray__init/grow/new/exit/delete/add/dup_entry_from/filter/poll/fprintf`.
- Dependencies: `array.h`, libc allocators, `poll(2)`.
- Integration role: reusable infrastructure for tools that monitor many FDs and need lightweight metadata/compaction logic.
- Risks: `fdarray__grow()` frees the newly reallocated `entries` pointer on `priv` realloc failure, leaving original allocation leaked and `fda->entries` dangling conceptually; `filter()` marks dead entries but does not compact, so `nr` remains high.
- Study notes: design favors stable indexes over compaction; `priv` union lets callers attach either index or pointer data.

## `sources/bpf-next/tools/lib/api/fd/array.h`
- Purpose: public structure and API declarations for `fdarray`.
- Important symbols: `struct fdarray`, nested `priv` union/flags, `enum fdarray_flags`, helper `fdarray__available_entries()`.
- Dependencies: forward-declared `struct pollfd`, `<stdio.h>`.
- Integration role: header consumed by tools using libapi FD management.
- Risks: comment explicitly forbids external replacement of `priv`; callers must respect allocation ownership and the fact that arrays may reallocate.
- Study notes: `fdarray_flag__nonfilterable` changes `filter()` counting semantics without preventing event zeroing.

## `sources/bpf-next/tools/lib/api/fs/cgroup.c`
- Purpose: locate a cgroup v1 subsystem mountpoint, with cgroup v2 fallback and one-entry cache.
- Important symbols: `struct cgroupfs_cache_entry`, static `cached`, `cgroupfs_find_mountpoint()`.
- Dependencies: parses `/proc/mounts`; uses `fs.h` for `PATH_MAX`.
- Integration role: utility for tools that need to discover where a cgroup controller is mounted.
- Risks: cache is global and not thread-safe; only caches last subsystem; string parsing is ad hoc and may be brittle; fallback to v2 path is generic and may not satisfy controller-specific expectations.
- Study notes: logic intentionally prefers a matching v1 hierarchy if present, otherwise remembers a v2 mount discovered during scan.

## `sources/bpf-next/tools/lib/api/fs/fs.c`
- Purpose: generic filesystem mountpoint discovery/mount helpers plus file/sysfs/procfs read-write utilities.
- Important symbols: `struct fs`, `FS(...)` macro generating `sysfs__mountpoint()` etc., mount discovery via env override/known paths/`/proc/mounts`, `filename__read_*`, `sysfs__read_*`, `sysfs__write_int`, `sysctl__read_int`.
- Dependencies: libc, `statfs`, `mount`, pthread once/mutex, internal `io` and debug helpers.
- Integration role: core substrate for many tools to find debugfs/tracefs/sysfs/procfs/bpf fs and interact with text files safely enough.
- Risks: `mount_overload()` is buggy because `snprintf(upper_name, name_len, ...)` uses too-small size and likely truncates env var names; `filename__write_int()` writes full 64-byte buffer, not string length; some helpers silently return generic `-1` rather than preserving errno discipline.
- Study notes: this file is important because many higher-level helpers inherit its semantics and bugs; read comments around env overrides and trace/debugfs fallback carefully.

## `sources/bpf-next/tools/lib/api/fs/fs.h`
- Purpose: public declarations for filesystem discovery and text-file I/O helpers.
- Important symbols: `FS(name)` declaration macro expansion, `PATH_MAX` fallback, mountpoint APIs, `cgroupfs_find_mountpoint()`, `filename__*`, `procfs__read_str`, `sysfs__*`, `sysctl__read_int`.
- Dependencies: `<stdbool.h>`, `<unistd.h>`.
- Integration role: libapi’s public fs helper surface.
- Risks: APIs are thin and inherit unit/format assumptions from sysfs/procfs files; return conventions vary between negative errno and plain `-1`.
- Study notes: comments document caching behavior of `xxxx__mountpoint()` and `xxxx__mount()`.

## `sources/bpf-next/tools/lib/api/fs/tracing_path.c`
- Purpose: build tracefs/debugfs tracing paths and provide helpers for opening event directories and rendering tracepoint-open errors.
- Important symbols: static `tracing_path`, `tracing_path_mount()`, `tracing_path_set()`, `get_tracing_file()`, `get_events_file()`, `tracing_events__opendir()`, `tracing_path__strerror_open_tp()`.
- Dependencies: `fs.h`, `tracing_path.h`, directory APIs, `str_error_r`, `asprintf`.
- Integration role: centralizes “where is tracing mounted?” logic for perf-style tracepoint consumers.
- Risks: `tracing_events__opendir()` frees with `put_events_file(path)` even though `path` came from `get_tracing_file()`, which works only because both wrappers call `free`; error rendering depends on global mutable `tracing_path`.
- Study notes: fallback order is tracefs first, then debugfs `/tracing`; error text is intentionally user-facing.

## `sources/bpf-next/tools/lib/api/fs/tracing_path.h`
- Purpose: public tracing-path helper declarations.
- Important symbols: directory scan/open APIs, path getters/setters, `zput_events_file(ptr)` cleanup macro, error-string helper.
- Dependencies: `<linux/types.h>`, `<dirent.h>`.
- Integration role: exported interface for tracepoint path resolution in tools.
- Risks: `zput_events_file` assumes heap-allocated string from matching getter.
- Study notes: header is small; semantics mostly live in `tracing_path.c`.

## `sources/bpf-next/tools/lib/api/io.h`
- Purpose: header-only buffered read utility for simple fd parsing.
- Important symbols: `struct io`, `io__init`, `io__fill_buffer`, `io__get_char`, `io__get_hex`, `io__get_dec`, `io__getdelim`, `io__getline`.
- Dependencies: libc I/O primitives, `poll`, `<linux/types.h>`, `bool`.
- Integration role: internal lightweight alternative to `FILE*` for procfs/sysfs/debugfs readers.
- Risks: comments say “Set true on when the end of file on read error” reflecting shared EOF/error state; `io__getdelim` frees previous `*line_out` every call; integer readers silently truncate on overflow.
- Study notes: timeout support is built into the object and can turn nonblocking-style read loops into bounded waits.

## `sources/bpf-next/tools/lib/api/io_dir.h`
- Purpose: header-only low-level directory iteration wrapper around `getdents64`.
- Important symbols: arch fallback `SYS_getdents64` numbers, `perf_getdents64()`, `struct io_dirent64`, `struct io_dir`, `io_dir__init/rewinddir/readdir/is_dir`.
- Dependencies: direct syscall interface, dirent/stat constants, `bool`.
- Integration role: fast directory scanning without libc `DIR*` overhead, useful in performance-sensitive tools.
- Risks: hardcoded syscall numbers are architecture-sensitive maintenance points; internal buffer only holds four `io_dirent64` objects worth of bytes, so refill frequency is high; `io_dir__is_dir` mutates `d_type`.
- Study notes: handles `DT_UNKNOWN` by `fstatat`, which is essential for portable directory type checks on some filesystems.

## `sources/bpf-next/tools/lib/argv_split.c`
- Purpose: whitespace-only string splitting into `argv` form plus corresponding free helper.
- Important symbols: `skip_arg`, `count_argc`, `argv_free`, `argv_split`.
- Dependencies: kernel-style helpers `skip_spaces`, `isspace`, `strndup`.
- Integration role: convenience parser for simple command/config strings in tooling.
- Risks: no shell quoting or escaping support by design; partial allocation failure tears down whole argv; interface is easy to misuse if caller expects shell semantics.
- Study notes: intentionally mirrors kernel helper behavior in userspace form.

## `sources/bpf-next/tools/lib/bitmap.c`
- Purpose: userspace copy of kernel bitmap helper implementations.
- Important symbols: `__bitmap_weight`, `__bitmap_or`, `bitmap_scnprintf`, `__bitmap_and`, `__bitmap_equal`, `__bitmap_intersects`, `__bitmap_set/clear`, `__bitmap_andnot`, `__bitmap_subset`, `__bitmap_xor`.
- Dependencies: `<linux/bitmap.h>` and its bit helpers/macros.
- Integration role: shared bitset operations for tools that reuse kernel bitmap APIs and formats.
- Risks: correctness depends on matching kernel bitmap macro semantics and word size; several functions assume caller-sized storage via `BITS_TO_LONGS(bits)`.
- Study notes: `bitmap_scnprintf` emits comma-separated ranges rather than raw hex, which matters for user-visible cpumask formatting.

## `sources/bpf-next/tools/lib/bpf/Makefile`
- Purpose: top-level build/install/check logic for `libbpf` static and shared libraries, generated helper defs, headers, and pkg-config metadata.
- Important symbols/config: derives `LIBBPF_VERSION` from `libbpf.map`; builds separate shared/static object dirs; generates `bpf_helper_defs.h` from `scripts/bpf_doc.py`; ABI checks `check_abi` and version consistency `check_version`; installs headers to `include/bpf`.
- Dependencies: tool build infrastructure, `readelf`, `grep/sed/awk`, `libelf`, `zlib`, kernel UAPI headers, `scripts/bpf_doc.py`.
- Integration role: canonical packaging/build definition for libbpf within the kernel tools tree.
- Risks: ABI/version checks depend on external tool output formats; build emits warnings if tools copy of UAPI headers diverges from kernel tree; many variables (`OUTPUT`, `srctree`, `building_out_of_srctree`) affect path resolution.
- Study notes: useful file for understanding how libbpf maintains symbol versioning discipline and dual static/shared builds from the same sources.
