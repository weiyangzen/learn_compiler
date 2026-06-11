## `sources/libbpf/include/uapi/linux/bpf_common.h`
Purpose: minimal classic-BPF/eBPF opcode taxonomy shared as UAPI. It defines bit-extraction macros (`BPF_CLASS`, `BPF_SIZE`, `BPF_MODE`, `BPF_OP`, `BPF_SRC`) plus opcode constants for load/store, ALU, and jump classes.

Important symbols/configuration: `BPF_LD`..`BPF_MISC`, size selectors `BPF_W/H/B`, addressing modes `BPF_IMM/ABS/IND/MEM/LEN/MSH`, ALU/jump ops like `BPF_ADD`, `BPF_JEQ`, and source selectors `BPF_K/BPF_X`. `BPF_MAXINSNS` defaults to `4096` unless already defined by the includer.

Dependencies/integration: standalone header with no includes; intended to be consumed by user space and kernel-facing tooling that encodes/decodes BPF instructions.

Risks/study notes: this file exposes classic encoding bitfields only; comment notes `BPF_DW` exists for eBPF but is not defined here. Consumers must treat these constants as ABI-stable wire encoding, not convenience enums.

## `sources/libbpf/include/uapi/linux/btf.h`
Purpose: UAPI definition of BTF binary format layout, type records, and per-kind trailing payload structures. This is a core ABI for libbpf’s type introspection, CO-RE relocation support, and kernel/user BTF exchange.

Important symbols/configuration: `BTF_MAGIC`, `BTF_VERSION`, `struct btf_header`, `struct btf_type`, kind extraction macros (`BTF_INFO_KIND/VLEN/KFLAG`), kind enum `BTF_KIND_*`, and trailing record structs like `btf_enum`, `btf_array`, `btf_member`, `btf_param`, `btf_var`, `btf_var_secinfo`, `btf_decl_tag`, `btf_enum64`. Hard limits are encoded via `BTF_MAX_TYPE`, `BTF_MAX_NAME_OFFSET`, `BTF_MAX_VLEN`.

Dependencies/integration: depends only on `<linux/types.h>`. Layout comments explicitly document when extra records follow `struct btf_type`, which is essential for any parser or serializer.

Risks/study notes: this is layout-sensitive ABI code; wrong interpretation of `info`, `kind_flag`, or trailing payload counts will corrupt parsing. `struct btf_decl_tag` indentation is inconsistent but semantically irrelevant. Study the distinction between `size` vs `type` union usage per kind and the bitfield encoding for `BTF_KIND_INT` and member offsets.

## `sources/libbpf/include/uapi/linux/fcntl.h`
Purpose: Linux UAPI extensions around `fcntl`/`openat`-family interfaces, beyond arch-specific base definitions. It centralizes Linux-specific command numbers, seal flags, delegation struct, directory notification flags, special dirfd/pidfd-like negative constants, and `AT_*` flags.

Important symbols/configuration: `F_SETLEASE`..`F_SETDELEG`, seal bits `F_SEAL_*`, write lifetime hints `RWH_WRITE_LIFE_*`, `struct delegation`, directory notify bits `DN_*`, special descriptors like `AT_FDCWD`, `PIDFD_SELF_THREAD`, and generic/per-syscall `AT_*` flags including rename and execveat2 flags.

Dependencies/integration: includes `<asm/fcntl.h>`, `<linux/openat2.h>`, and `<linux/types.h>`, so it layers generic Linux additions on top of arch ABI and openat2 definitions.

Risks/study notes: multiple `AT_*` values intentionally overlap across syscalls, with comments declaring misuse as undefined behavior; consumers must scope them to the right syscall. Negative FD constants are reserved ABI values and must not be treated as ordinary errors.

## `sources/libbpf/include/uapi/linux/if_link.h`
Purpose: very large rtnetlink UAPI for network link/device configuration, stats, nested link-type attributes, and XDP/link offload metadata. It is the main schema header for link-related netlink messages that libbpf and adjacent networking tools may consume.

Important symbols/configuration: `rtnl_link_stats`, `rtnl_link_stats64`, `rtnl_hw_stats64`, `rtnl_link_ifmap`, top-level `IFLA_*` enum, address-family nests (`IFLA_INET_*`, `IFLA_INET6_*`), and many subsystem-specific nested attribute enums for bridge, bridge port, VLAN, MACVLAN, VXLAN, GENEVE, bonding, SR-IOV, XDP, tun, rmnet, etc. XDP integration points include `XDP_FLAGS_*`, `XDP_ATTACHED_*`, and `IFLA_XDP_*`.

Dependencies/integration: includes `<linux/types.h>` and `<linux/netlink.h>`. The header defines netlink attribute IDs and fixed structs that are serialized over rtnetlink, so parsers/builders must respect numeric ordering and nested layouts.

Risks/study notes: this is ABI-heavy and append-only in practice; enum ordering and struct field layout must remain stable. Many comments specify read-only attributes, units, defaults, or special nesting, which are essential for correct tooling. Study it as a schema catalog rather than an algorithmic implementation.

## `sources/libbpf/include/uapi/linux/if_xdp.h`
Purpose: UAPI for AF_XDP sockets and UMEM/ring layout. It defines socket flags, mmap offsets, register/config structs, statistics, descriptor format, and transmit metadata/offload signaling.

Important symbols/configuration: `XDP_SHARED_UMEM`, `XDP_COPY`, `XDP_ZEROCOPY`, `XDP_USE_NEED_WAKEUP`, `XDP_USE_SG`; `struct sockaddr_xdp`; ring layout structs `xdp_ring_offset` and `xdp_mmap_offsets`; socket option numbers `XDP_MMAP_OFFSETS`..`XDP_MAX_TX_SKB_BUDGET`; `struct xdp_umem_reg`, `xdp_statistics`, `xdp_options`, `xsk_tx_metadata`, and `xdp_desc`. Descriptor option bits are `XDP_PKT_CONTD` and `XDP_TX_METADATA`.

Dependencies/integration: depends only on `<linux/types.h>`. It bridges AF_XDP user space, NIC driver behavior, and XDP program execution semantics.

Risks/study notes: ring offsets and descriptor layout are strict ABI; any mismatch breaks shared-memory communication. The comments around `NEED_WAKEUP`, scatter-gather, and offload metadata are operationally important because behavior changes depend on opt-in flags.

## `sources/libbpf/include/uapi/linux/netdev.h`
Purpose: auto-generated generic-netlink UAPI header for the `netdev` family. It defines feature bitmasks, queue/NAPI/page-pool schema enums, command IDs, and multicast group names.

Important symbols/configuration: `NETDEV_FAMILY_NAME`, `NETDEV_FAMILY_VERSION`, feature enums `netdev_xdp_act`, `netdev_xdp_rx_metadata`, `netdev_xsk_flags`, queue-related enums, large attribute ID enums like `NETDEV_A_DEV_*`, `NETDEV_A_PAGE_POOL_*`, `NETDEV_A_NAPI_*`, `NETDEV_A_QUEUE_*`, `NETDEV_A_QSTATS_*`, and command enum `NETDEV_CMD_*`.

Dependencies/integration: generated from `Documentation/netlink/specs/netdev.yaml`; this is schema output, not hand-maintained logic. Consumers should align message construction/parsing with the generated attribute IDs and command set.

Risks/study notes: because it is generated, local edits would be overwritten; regeneration source is documented in comments. Numeric gaps in some enums are deliberate ABI/layout choices, not mistakes.

## `sources/libbpf/include/uapi/linux/netlink.h`
Purpose: foundational netlink UAPI defining socket families, message headers, flags, alignment helpers, error reporting, mmap transport structs, generic attribute header format, and attribute policy metadata types.

Important symbols/configuration: `NETLINK_*` family numbers, `struct sockaddr_nl`, `struct nlmsghdr`, message flags `NLM_F_*`, helpers like `NLMSG_ALIGN`, `NLMSG_DATA`, `NLMSG_NEXT`, `NLMSG_OK`, control message types `NLMSG_ERROR/DONE`, `struct nlmsgerr`, `enum nlmsgerr_attrs`, `struct nlattr`, `NLA_F_*`, alignment macros, `struct nla_bitfield32`, and policy enums `netlink_attribute_type` and `netlink_policy_type_attr`.

Dependencies/integration: includes `<linux/const.h>`, `<linux/socket.h>`, and `<linux/types.h>`. This header underpins `if_link.h`, `netdev.h`, and any libbpf netlink helper code.

Risks/study notes: correctness depends on honoring alignment macros and nested/network-byte-order flags. The policy enums are introspection metadata, not actual attribute payload values; parsers must not conflate them.

## `sources/libbpf/include/uapi/linux/openat2.h`
Purpose: compact UAPI for `openat2(2)` argument struct and path-resolution restriction flags.

Important symbols/configuration: `struct open_how` with `flags`, `mode`, and `resolve`; resolution flags `RESOLVE_NO_XDEV`, `RESOLVE_NO_MAGICLINKS`, `RESOLVE_NO_SYMLINKS`, `RESOLVE_BENEATH`, `RESOLVE_IN_ROOT`, `RESOLVE_CACHED`.

Dependencies/integration: depends only on `<linux/types.h>` and is re-exported via `fcntl.h`.

Risks/study notes: comments explicitly state stricter validation than `openat(2)` for unknown flag bits and `mode` usage. This file is pure ABI surface; semantics live in the syscall implementation, not here.

## `sources/libbpf/include/uapi/linux/perf_event.h`
Purpose: major UAPI definition for `perf_event_open`, perf record formats, mmap page ABI, ioctl numbers, event/sample enums, and memory/branch metadata encodings. This is central for libbpf features that attach BPF to perf events or consume perf buffers.

Important symbols/configuration: event type enums (`perf_type_id`, `perf_hw_id`, `perf_sw_ids`), sample format bits `PERF_SAMPLE_*`, branch sample bits, `struct perf_event_attr` with versioned size constants `PERF_ATTR_SIZE_VER0..VER9`, ioctl numbers `PERF_EVENT_IOC_*`, `struct perf_event_mmap_page`, record misc flags, `struct perf_event_header`, `enum perf_event_type`, `union perf_mem_data_src`, `struct perf_branch_entry`, and `union perf_sample_weight`.

Dependencies/integration: includes `<linux/types.h>`, `<linux/ioctl.h>`, and `<asm/byteorder.h>`. This header exposes both syscall input ABI and ring-buffer output ABI.

Risks/study notes: this file is dense with versioning, bitfields, endian-sensitive unions, and overloaded record formats controlled by `sample_type`/`read_format`; parsing errors are easy. Comments are effectively part of the ABI contract because many payload layouts are conditional.

## `sources/libbpf/include/uapi/linux/pkt_cls.h`
Purpose: traffic-control classifier/action UAPI definitions. It covers action attribute enums, generic action opcodes, policing structs, classifier flags, and schemas for u32, route, fw, flow, basic, cgroup, BPF, flower, matchall, and ematch classifiers.

Important symbols/configuration: action enums `TCA_ACT_*`, action flags `TCA_ACT_FLAGS_*`, action results `TC_ACT_*` including extended opcodes `TC_ACT_JUMP` and `TC_ACT_GOTO_CHAIN`, classifier flags `TCA_CLS_FLAGS_*`, `struct tc_police`, `struct tcf_t`, `struct tc_cnt`, `struct tc_u32_sel`, `struct tc_u32_mark`, `TCA_BPF_*`, large `TCA_FLOWER_*` attribute space, and ematch structures `tcf_ematch_tree_hdr` / `tcf_ematch_hdr`.

Dependencies/integration: depends on `<linux/types.h>` and `<linux/pkt_sched.h>`. It is paired with `pkt_sched.h` for `tc` netlink payload construction.

Risks/study notes: this is another schema-heavy ABI header where enum numbers matter. `struct tc_u32_sel` uses `__struct_group`, so it depends on the compatibility macro contract from `linux/stddef.h`. The flower classifier section is especially broad and likely most relevant for offload-aware BPF/tc integration.

## `sources/libbpf/include/uapi/linux/pkt_sched.h`
Purpose: traffic-control scheduler/qdisc UAPI definitions, including generic handles, rate specs, queue stats, and configuration/xstats structs for many qdiscs.

Important symbols/configuration: handle macros `TC_H_*`, priorities `TC_PRIO_*`, `struct tc_stats`, `tc_estimator`, `tc_ratespec`, `tc_sizespec`, then per-qdisc schemas and enums for FIFO, prio, multiq, tbf, sfq, red, gred, choke, htb, hfsc, netem, drr, mqprio, sfb, qfq, codel, fq_codel, fq, hhf, pie, fq_pie, cbs, etf, cake, taprio, ets, and dualpi2.

Dependencies/integration: includes `<linux/const.h>` and `<linux/types.h>`. It is a base dependency of `pkt_cls.h` and of any userspace tc control-plane tooling.

Risks/study notes: units vary heavily across structs and are documented in comments, so consumers cannot safely infer them. This file is ABI catalog material rather than executable logic; focus on handle encoding, qdisc-specific attribute enums, and which structs are paired with which `TCA_*` attribute.

## `sources/libbpf/include/uapi/linux/stddef.h`
Purpose: Linux UAPI compatibility helpers for inline annotation, mirrored struct groups, flexible arrays, and counted-by annotations across C/C++ and kernel/user builds.

Important symbols/configuration: `__always_inline`, `__struct_group_tag`, `__struct_group`, `__DECLARE_FLEX_ARRAY`, `__counted_by*` fallbacks, and `__kernel_nonstring`.

Dependencies/integration: standalone helper header. It is directly relevant to headers here that use `__struct_group`, notably `pkt_cls.h`.

Risks/study notes: these macros exist to preserve ABI-safe layout tricks across language modes; changing them can silently alter struct layout or compilation behavior. The C++ special case for flexible arrays is a notable portability accommodation.

## `sources/libbpf/scripts/build-fuzzers.sh`
Purpose: build automation for libbpf fuzzing, including sanitizer setup, local `elfutils/libelf` bootstrap, static libbpf build, and final fuzzer binary link.

Important symbols/configuration: environment-controlled knobs `SANITIZER`, `CC/CFLAGS`, `CXX/CXXFLAGS`, `OUT`, `LIB_FUZZING_ENGINE`, `SKIP_LIBELF_REBUILD`. The script special-cases MSan (`-U_FORTIFY_SOURCE`) and UBSan alignment checks, clones `elfutils`, checks out pinned commit `67a187d4c1790058fc7fd218317851cb68bb087c`, patches `configure.ac`, builds `libelf`, then builds `src/libbpf.a` and links `fuzz/bpf-object-fuzzer`.

Dependencies/integration: requires git, autotools, make, clang toolchain, static zlib, and internet access for `elfutils`. It integrates with OSS-Fuzz/CIFuzz style environments via sanitizer flags and seed corpus copying.

Risks/study notes: it mutates and rebuilds a vendored `elfutils` checkout in-place, so reproducibility depends on that external git commit remaining available. The static link line assumes `-l:libz.a` availability, which is environment-sensitive.

## `sources/libbpf/scripts/coverity.sh`
Purpose: CI helper to run Coverity Scan builds and upload results. It is adapted from Coverity’s Travis script with local changes noted inline.

Important symbols/configuration: required env vars `COVERITY_SCAN_PROJECT_NAME`, `COVERITY_SCAN_NOTIFICATION_EMAIL`, `COVERITY_SCAN_BRANCH_PATTERN`, `COVERITY_SCAN_BUILD_COMMAND`, `COVERITY_SCAN_TOKEN`; Travis-specific gating via `TRAVIS_PULL_REQUEST` and `TRAVIS_BRANCH`; tool cache locations under `/var/tmp`; upload permission check via Coverity API; build execution through `cov-build`; result tarball upload.

Dependencies/integration: depends on `curl`, `wget`, `ruby`, `tar`, git, and a Travis-like environment model. Local modifications adjust temp paths and accept HTTP `200` instead of historical `201`.

Risks/study notes: hard dependency on Travis environment variable conventions makes this brittle outside Travis or compatible CI. It uses `eval` on `COVERITY_SCAN_BUILD_COMMAND_PREPEND`, so caller-controlled shell content is executed directly.

## `sources/libbpf/scripts/mailmap-update.sh`
Purpose: regenerate libbpf’s `.mailmap` using contributor emails from the current git history and authoritative mappings from a Linux repo’s `.mailmap`.

Important symbols/configuration: positional args `<libbpf-repo> <linux-repo>`, derived paths `LIBBPF_MAILMAP` and `LINUX_MAILMAP`, helper `grep_lines`, and a temp file cleaned by `trap`. It gathers unique author emails from `git log --format='<%ae>'`, greps matching lines in Linux’s `.mailmap`, and writes the sorted unique result to libbpf’s `.mailmap`.

Dependencies/integration: requires running in a git checkout whose history should drive the selected emails; used by `sync-kernel.sh` after syncing commits.

Risks/study notes: matching is purely by exact email suffix regex and discards unmapped contributors, so output quality depends entirely on Linux `.mailmap` coverage. It overwrites `.mailmap` rather than merging with local-only entries.

## `sources/libbpf/scripts/sync-kernel.sh`
Purpose: high-complexity maintenance script for syncing libbpf from Linux kernel trees. It identifies relevant commits, cherry-picks them onto a squashed baseline, rewrites paths into libbpf repo layout, applies patches into the libbpf repo, regenerates helper artifacts, updates checkpoints/mailmap, and verifies resulting content parity.

Important symbols/configuration: required args `<libbpf-repo> <kernel-repo> <bpf-branch>`, overridable baselines `BPF_NEXT_BASELINE`, `BPF_BASELINE`, manual mode `MANUAL_MODE`, large `PATH_MAP` mapping Linux tree paths to libbpf repo paths, exclusion regexes, and `LIBBPF_TREE_FILTER` for `git filter-branch` path rewriting plus UAPI include normalization. Core helpers are `commit_desc`, `commit_signature`, `cherry_pick_commits`, and `cleanup`.

Dependencies/integration: heavy dependence on git plumbing (`rev-list`, `commit-tree`, `filter-branch`, `format-patch`, `am`, `cherry-pick`), Linux `scripts/bpf_doc.py`, and the repo checkpoint files. It also calls `mailmap-update.sh` and regenerates `src/bpf_helper_defs.h`.

Risks/study notes: this script is powerful and invasive, with many branches/tags created and deleted, interactive prompts on ambiguity/conflicts, and multiple history-rewriting steps. `git filter-branch` is slow/deprecated but used here as the main transformation engine. The final consistency diff against a transformed Linux view is the main integrity guardrail.

## `sources/libbpf/src/Makefile`
Purpose: build/install recipe for libbpf static and shared libraries plus pkg-config metadata and headers. It is the primary build configuration for `sources/libbpf/src`.

Important symbols/configuration: version variables (`LIBBPF_MAJOR_VERSION=1`, `MINOR=8`, `PATCH=0`), ABI map consistency check against `libbpf.map`, override helper `allow-override`, tool variables `CC`, `LD`, `PKG_CONFIG`, include paths, shared/static object dirs, object list `OBJS`, install destinations (`PREFIX`, `LIBDIR`, `INCLUDEDIR`, `UAPIDIR`), and `BUILD_STATIC_ONLY` gating for shared library generation. Targets build `libbpf.a`, symlinked `libbpf.so*`, `libbpf.pc`, install headers/UAPI headers/pkgconfig, and cleanup/tags/cscope helpers.

Dependencies/integration: prefers `pkg-config` for `libelf` and `zlib` flags, otherwise falls back to `-lelf -lz`. The object list shows the core compilation units that make up libbpf, including BTF, linker, netlink, ELF, CO-RE, USDT, and feature handling.

Risks/study notes: the release version is enforced against the symbol version script, so mismatched release metadata fails the build early. Shared builds add `-fPIC -fvisibility=hidden -DSHARED`; consumers debugging symbol export issues should inspect this plus `libbpf.map`. Installation deliberately excludes UAPI headers from the default `install` target because another package may own them.
