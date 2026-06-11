## `sources/bpftool/include/uapi/linux/bpf_common.h`
- Purpose: minimal UAPI header for classic BPF/eBPF instruction encoding constants. It defines bit masks/macros used to decode instruction class, size, mode, ALU/JMP op, and source operand.
- Important symbols: `BPF_CLASS`, `BPF_SIZE`, `BPF_MODE`, `BPF_OP`, `BPF_SRC`; opcode constants like `BPF_LD`, `BPF_JMP`, `BPF_ADD`, `BPF_JEQ`, `BPF_K`, `BPF_X`; `BPF_MAXINSNS` defaults to `4096`.
- Dependencies: standalone except for preprocessor guards; consumed by code that parses raw BPF instructions.
- Integration role: `cfg.c` uses `BPF_CLASS`, `BPF_OP`, `BPF_JMP`, `BPF_JMP32`, `BPF_CALL`, `BPF_EXIT`, `BPF_JA`, and `BPF_PSEUDO_CALL`-adjacent instruction semantics to split CFGs.
- Risks: this is ABI-defining material; any mismatch with kernel UAPI changes instruction decoding and control-flow analysis. `BPF_MAXINSNS` fallback can diverge if kernel/userspace disagree.
- Study notes: distinguishes classic BPF layout and comments on eBPF `BPF_DW`; good starting point for understanding branch classification in bpftool CFG logic.

## `sources/bpftool/include/uapi/linux/btf.h`
- Purpose: UAPI definition of BTF binary format: header, type records, auxiliary record layouts, kind enums, and accessor macros.
- Important symbols: `struct btf_header`, `struct btf_type`, `BTF_INFO_KIND/VLEN/KFLAG`, `BTF_KIND_*`, integer/bitfield helpers, `struct btf_member`, `struct btf_param`, `struct btf_var_secinfo`, `struct btf_decl_tag`, `struct btf_enum64`.
- Dependencies: includes `<linux/types.h>` only; layout is consumed directly by libbpf and bpftool.
- Integration role: central ABI for `src/btf.c` and `src/btf_dumper.c`; those files interpret members, enums, decl tags, func prototypes, datasecs, and type/tag chains according to these definitions.
- Risks: packed binary layout and bitfield semantics are correctness-critical. The `info` field multiplexes kind/vlen/flags, so mistakes in masking shift output or type traversal badly. Enum64 and decl-tag support matter for newer kernels.
- Study notes: note the split between `size` and `type` in `struct btf_type`, and that many kinds append variable-length payloads immediately after the base struct.

## `sources/bpftool/include/uapi/linux/const.h`
- Purpose: shared constant/bit/align macros usable from both C and assembler.
- Important symbols: `_AC`, `_AT`, `_UL`, `_ULL`, `_BITUL`, `_BITULL`, `_BIT128`, `__ALIGN_KERNEL`, `__ALIGN_KERNEL_MASK`, `__KERNEL_DIV_ROUND_UP`.
- Dependencies: none beyond preprocessor environment and C type system.
- Integration role: indirectly supports other UAPI headers, especially alignment helpers used in netlink mmap macros.
- Risks: dual C/asm behavior means subtle type differences are intentional; misuse can cause truncation or sign issues. `_BIT128` is explicitly unavailable for asm.
- Study notes: this header is infrastructure, not bpftool-specific logic; relevant mainly because other UAPI headers depend on its alignment conventions.

## `sources/bpftool/include/uapi/linux/if_link.h`
- Purpose: very large rtnetlink UAPI for network link/device configuration, statistics, and nested attribute schemas.
- Important symbols/config: `rtnl_link_stats64`, `rtnl_hw_stats64`, `IFLA_*` top-level link attributes, bridge/bridge-port attribute enums, VLAN/MACVLAN/VRF/MACSEC/IPVLAN/VXLAN/GENEVE/BOND/VF/XDP/TUN/etc. attribute namespaces, `XDP_FLAGS_*`, `IFLA_XDP_*`.
- Dependencies: includes `<linux/types.h>` and `<linux/netlink.h>`; relies on netlink attribute encoding rules from the latter.
- Integration role: defines wire-format constants for any bpftool or libbpf paths interacting with link-related netlink APIs, especially XDP attachment state and interface metadata.
- Risks: extremely ABI-sensitive. The many nested enums must stay in sync with kernel expectations; userspace parsing errors typically show up as silent wrong attribute interpretation rather than compile failures.
- Study notes: for bpftool-relevant reading, the XDP section is the highest-signal subset, but this mirror carries the broader header because netlink integration shares the same namespace.

## `sources/bpftool/include/uapi/linux/netlink.h`
- Purpose: core netlink UAPI definitions: protocols, message header/layout, flags, socket options, mmap support, and attribute encoding.
- Important symbols: `NETLINK_*` families, `struct sockaddr_nl`, `struct nlmsghdr`, `NLM_F_*`, `NLMSG_*` alignment/accessor macros, `struct nlmsgerr`, `enum nlmsgerr_attrs`, `struct nlattr`, `NLA_F_*`, `NLA_ALIGN`, `struct nla_bitfield32`.
- Dependencies: includes `<linux/kernel.h>`, `<linux/socket.h>`, `<linux/types.h>`; some macros rely on alignment helpers from kernel headers.
- Integration role: base ABI for `if_link.h` and traffic-control headers. Any userspace code building/parsing rtnetlink messages depends on these structures and alignment rules.
- Risks: alignment helpers (`NLMSG_ALIGN`, `NLA_ALIGN`) are binary-format critical. Miscomputed lengths or misuse of nested/net-byte-order flags produce malformed netlink messages.
- Study notes: keep track of the two-layer framing: `nlmsghdr` for whole messages, `nlattr` for TLV payloads inside them.

## `sources/bpftool/include/uapi/linux/perf_event.h`
- Purpose: UAPI for perf events, sampling formats, record types, mmap ring buffer layout, and perf/BPF integration hooks.
- Important symbols/config: `enum perf_type_id`, `perf_event_sample_format`, `perf_branch_sample_type`, `struct perf_event_attr`, `PERF_ATTR_SIZE_VER*`, `PERF_EVENT_IOC_*`, `struct perf_event_mmap_page`, `enum perf_event_type`, `PERF_RECORD_BPF_EVENT`, `union perf_mem_data_src`, `struct perf_branch_entry`.
- Dependencies: includes `<linux/types.h>`, `<linux/ioctl.h>`, `<asm/byteorder.h>`; endian-dependent unions are gated on `__LITTLE_ENDIAN_BITFIELD` / `__BIG_ENDIAN_BITFIELD`.
- Integration role: provides ABI for perf-based BPF event reporting and profiling. bpftool may rely on these definitions when inspecting BPF/perf interactions or consuming kernel-exported structures.
- Risks: very dense forward/backward-compatible ABI. `struct perf_event_attr` size-versioning and packed bitfields are especially fragile. Endianness guards are mandatory for memory-source and weight unions.
- Study notes: the visible BPF-relevant pieces are `PERF_COUNT_SW_BPF_OUTPUT`, `PERF_RECORD_BPF_EVENT`, and `PERF_EVENT_IOC_QUERY_BPF`, but the file also defines the full surrounding perf record ecosystem.

## `sources/bpftool/include/uapi/linux/pkt_cls.h`
- Purpose: traffic-control classifier/action UAPI, including tc action opcodes, policing, u32/flower/BPF classifier attributes, and ematch metadata.
- Important symbols: `TC_ACT_*`, extended action encoding macros, `struct tc_police`, `TCA_*` action/classifier enums, `TCA_BPF_*`, `TCA_FLOWER_*`, `TCF_EM_*`, `struct tc_u32_sel`, `struct tcf_ematch_hdr`.
- Dependencies: includes `<linux/types.h>` and `<linux/pkt_sched.h>`; depends on qdisc/ratespec definitions from the latter.
- Integration role: paired with `tc_act/tc_bpf.h` for tc-BPF attachment/inspection and with rtnetlink attribute transport via other UAPI headers.
- Risks: classifier attribute namespaces are large and sparse; wrong enum values break interoperability. The extended action opcode/value packing is easy to mis-handle if treated as plain enums.
- Study notes: bpftool-specific relevance is strongest around `TCA_BPF_*` and action codes used when tc hooks run BPF programs.

## `sources/bpftool/include/uapi/linux/pkt_sched.h`
- Purpose: traffic-control scheduler/qdisc UAPI: generic stats, handles, rate specs, and many qdisc-specific option structures and netlink attribute enums.
- Important symbols/config: `struct tc_stats`, `struct tc_ratespec`, handle macros (`TC_H_*`), qdisc configs like `tc_tbf_qopt`, `tc_sfq_qopt_v1`, `tc_red_qopt`, `tc_htb_opt`, `tc_netem_qopt`, `tc_mqprio_qopt`, `tc_etf_qopt`, and many `TCA_*` namespaces.
- Dependencies: includes `<linux/types.h>` only, but serves as a dependency for classifier/action UAPIs.
- Integration role: provides the scheduler-side data model that tc classifiers/actions plug into. `pkt_cls.h` includes it directly.
- Risks: mixed units across structs are easy to misuse (`bytes`, `packets`, `usec`, `nsec`, fixed-point probabilities). Handle major/minor packing is ABI-visible.
- Study notes: although broad, this header mostly acts as shared tc vocabulary for bpftool’s mirrored UAPI surface rather than implementing local logic.

## `sources/bpftool/include/uapi/linux/tc_act/tc_bpf.h`
- Purpose: UAPI for the tc BPF action specifically.
- Important symbols: `struct tc_act_bpf { tc_gen; }`, `TCA_ACT_BPF_*` enum fields for timing, parameters, ops length/blob, FD, name, tag, and ID.
- Dependencies: includes `<linux/pkt_cls.h>` and thus inherits tc action/classifier definitions.
- Integration role: narrow schema for tc action instances backed by BPF programs; complements `TCA_BPF_*` classifier attrs from `pkt_cls.h`.
- Risks: tiny but ABI-critical. `tc_gen` macro expansion means field order comes from another header; consumers must match exact struct layout.
- Study notes: this file is mostly a namespace wrapper around tc BPF action metadata.

## `sources/bpftool/scripts/gh-label-release-assets.sh`
- Purpose: maintenance script to label GitHub release assets using the `gh` CLI.
- Important symbols/config: hardcoded `REPO="libbpf/bpftool"`, associative array `assets_labels`, release/asset ID lookup via `gh api`, interactive confirmation before PATCH.
- Dependencies: Bash with associative-array support, authenticated GitHub CLI, GitHub REST endpoints, user stdin.
- Integration role: release engineering utility; not part of bpftool runtime/build, but part of repository operations.
- Risks: assumes exact asset naming convention `bpftool-libbpf-${release_tag}-sources.tar.gz`; if missing, `asset_id` may be empty and PATCH may target nothing useful. Interactive prompt prevents unattended CI usage.
- Study notes: script labels only one asset pattern at present; extending it means adding entries to `assets_labels`.

## `sources/bpftool/scripts/mailmap-update.sh`
- Purpose: regenerate bpftool’s `.mailmap` from linux `.mailmap` entries matching current bpftool commit author emails.
- Important symbols/config: positional args `BPFTOOL_REPO` and `LINUX_REPO`, temporary file/trap cleanup, `git log --format='<%ae>' | sort -u`, `grep_lines` helper.
- Dependencies: Bash, `git`, `grep`, `sort`, `mktemp`; assumes current working directory’s git log is the bpftool repo history being queried.
- Integration role: contributor metadata sync, called by `sync-kernel.sh` after importing upstream changes.
- Risks: usage string says `./update-mailmap.sh` while filename is `mailmap-update.sh`. It only matches by author email suffix and overwrites bpftool `.mailmap` entirely; if linux `.mailmap` lacks desired aliases, data is lost.
- Study notes: the script intentionally tolerates missing matches with `grep ... || true`, so empty outputs are possible.

## `sources/bpftool/scripts/sync-kernel.sh`
- Purpose: heavyweight synchronization script to import bpftool-related changes from the upstream kernel tree into this mirror repository.
- Important symbols/config: environment overrides for baselines/tips (`BPF_NEXT_BASELINE`, `BPF_BASELINE`, `BPF_NEXT_TIP_COMMIT`, `BPF_TIP_COMMIT`, `SKIP_LIBBPF_UPDATE`, `MANUAL_MODE`); `PATH_MAP` controlling which kernel paths are mirrored and where; `BPFTOOL_TREE_FILTER` for `git filter-branch` path relocation.
- Dependencies: Bash, `git`, `awk`, `sed`, `patch`, `diff`, `wc`, `grep`, writable clones of bpftool and kernel repos, libbpf submodule access.
- Integration role: repository maintenance backbone. It updates libbpf, cherry-picks bpftool-related commits from `bpf-next` and `bpf`, rewrites a filtered kernel view, reapplies patches to the mirror, updates `.mailmap`, and verifies repository consistency.
- Risks: high operational complexity and many destructive-ish git operations (`checkout -b`, `branch -D`, `filter-branch`, `git am`, cherry-pick conflict handling). It relies on commit “signatures” derived from subject/body/shortstat, which can produce false matches or misses. Manual conflict resolution paths are integral.
- Study notes: `PATH_MAP` is the most important static artifact here because it documents exactly which kernel files subset A mirrors. Verification uses an expected-diff patch to normalize known repo divergences before diffing.

## `sources/bpftool/src/Makefile`
- Purpose: main build logic for bpftool, including libbpf vendoring/bootstrap build, feature detection, optional LLVM/libbfd/crypto support, skeleton generation, install, and docs.
- Important symbols/config: `BPF_DIR`, `LIBBPF_*`, `BOOTSTRAP_OUTPUT`, `LIBBPF_INTERNAL_HDRS`, `FEATURE_TESTS`, `SKIP_LLVM`, `SKIP_LIBBFD`, `SKIP_CRYPTO`, `VMLINUX_BTF_PATHS`, `BUILD_BPF_SKELS`, `BPFTOOL_BOOTSTRAP`, `SRCS`, `OBJS`.
- Dependencies: recursive libbpf build in `$(srctree)/libbpf/src`; feature probes via `Makefile.feature`; optional `llvm-config`, `clang`, `llvm-strip`, `libelf`, `zlib`, `zstd`, `libcap`, `libbfd`, `libcrypto`.
- Integration role: orchestrates two toolchains: host bpftool bootstrap binary for generating `vmlinux.h`/skeletons, and target bpftool binary for final build. Also imports kernel disassembler source as `disasm.o`.
- Risks: many build-time feature branches. Missing/incorrect `VMLINUX_BTF` disables skeleton generation and adds `-DBPFTOOL_WITHOUT_SKELETONS`; crypto/LLVM/libbfd toggles change source set and behavior. Bootstrap and target include paths must stay aligned with the libbpf header-copy rules.
- Study notes: the bootstrap path is central to understanding generated artifacts; `prog.o` depends on `profiler.skel.h`, `pids.o` on `pid_iter.skel.h`, so skeleton generation is a first-class build feature, not an optional post-step.

## `sources/bpftool/src/btf.c`
- Purpose: implements `bpftool btf` subcommands for listing BTF objects and dumping BTF either as raw JSON/text or reconstructed C headers.
- Important symbols/functions: `dump_btf_type`, `dump_btf_raw`, `dump_btf_c`, `dump_btf_kfuncs`, `sort_btf_c`, `merge_btf_files`, `do_dump`, `do_show`, `build_btf_tables`, `show_btf_plain/json`, `do_btf`; constants `KFUNC_DECL_TAG`, `FASTCALL_DECL_TAG`, `MAX_ROOT_IDS`, `MAX_BTF_FILES`.
- Dependencies: libbpf APIs (`btf__*`, `bpf_btf_get_fd_by_id`, `bpf_prog_get_info_by_fd`, `hashmap__*`), UAPI BTF definitions, JSON writer, and globals/helpers from `main.h` such as `json_output`, `json_wtr`, `base_btf`, `refs_table`, `p_err/p_info`, `cmd_select`.
- Integration role: user-facing BTF inspection engine. It can dump BTF from maps/programs/IDs/files, merge multiple split-BTF files against a base, emit `vmlinux.h`-style C declarations, and enumerate kernel/user BTF objects with attached prog/map references.
- Risks: many ABI-sensitive traversals over raw BTF payloads and type kinds. `dump_btf_type` casts appended payloads directly; malformed or unexpected BTF can surface as traversal errors. `dump_btf_kfuncs` uses string-prefix matching on decl tags. Sorting for C dump stability depends on custom ranking/hash heuristics, so output ordering is intentionally synthetic.
- Study notes: key design split is raw structural dump versus C emission through libbpf’s `btf_dump__dump_type`. The file also contains special handling for kernel modules, split-BTF fallback to `/sys/kernel/btf/vmlinux`, and multi-file merge/dedup flow.

## `sources/bpftool/src/btf_dumper.c`
- Purpose: pretty-printer for concrete data values according to BTF type metadata, plus helpers for emitting function signatures and source line info.
- Important symbols/functions: `btf_dumper_type`, `btf_dumper_do_type`, handlers for ints/enums/enum64/arrays/structs/vars/datasecs/pointers, `dump_prog_id_as_func_ptr`, `btf_dumper_type_only`, `btf_dump_linfo_plain/json/dotlabel`, `btf_dump_func`.
- Dependencies: libbpf BTF/BPF APIs, JSON writer, endian macros from `<asm/byteorder.h>`, bit helpers from `<linux/bitops.h>`, `main.h`. It also assumes a `struct btf_dumper` definition from elsewhere.
- Integration role: shared rendering layer for bpftool commands that need to show typed map contents, function-pointer-as-prog-ID decoding, or annotated source/graph output.
- Risks: bitfield/int128 handling is subtle and endian-dependent. Pointer dumping treats 32-bit values as potential BPF program IDs when `prog_id_as_func_ptr` is enabled, which is powerful but heuristic. Arrays are auto-rendered as strings only for narrow cases detected by `is_str_array`.
- Study notes: this file is value-oriented, unlike `btf.c`’s type-oriented dump. The line-info helpers also feed DOT graph labels and JSON/plain disassembly annotations.

## `sources/bpftool/src/cfg.c`
- Purpose: builds and dumps a control-flow graph for eBPF instruction streams as Graphviz DOT.
- Important symbols/functions: internal structs `cfg`, `func_node`, `bb_node`, `edge_node`; phases `cfg_partition_funcs`, `func_partition_bb_head/tail`, `func_add_special_bb`, `func_add_bb_edges`, `cfg_build`, `cfg_dump`, exported `dump_xlated_cfg`.
- Dependencies: Linux intrusive lists (`<linux/list.h>`), BPF instruction encoding macros from mirrored UAPI headers, `xlated_dumper.h` for `dump_xlated_for_graph`, and logging via `main.h`.
- Integration role: analyzes already-decoded instruction buffers and splits them first into subprograms/functions using pseudo-calls, then into basic blocks using jumps, then emits DOT with ENTRY/EXIT synthetic blocks.
- Risks: CFG discovery assumes kernel-style BPF instruction semantics and uses raw pointer arithmetic over instruction arrays. It distinguishes `BPF_CALL`, `BPF_EXIT`, `BPF_JA`, conditional jumps, and fallthrough; unexpected opcodes or malformed offsets would break graph correctness. Error handling is mostly OOM-or-bail.
- Study notes: there is no explicit verifier-style validation here; it assumes the input program is already valid enough for structural partitioning. The hidden/invisible ENTRY→EXIT edge is purely for nicer graph layout.

## `sources/bpftool/src/cfg.h`
- Purpose: small public interface for the CFG dumper.
- Important symbols: `dump_xlated_cfg(struct dump_data *dd, void *buf, unsigned int len, bool opcodes, bool linum);`
- Dependencies: `xlated_dumper.h` for `struct dump_data` and `bool`.
- Integration role: lets other bpftool code request DOT CFG output without exposing `cfg.c` internals.
- Risks: minimal; correctness depends entirely on `cfg.c` and the caller providing instruction buffer/length in the expected format.
- Study notes: the header confirms the CFG feature is output-only; no reusable CFG object is exported.
