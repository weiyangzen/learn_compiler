## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is a generated kernel type mirror, not hand-written logic. Its purpose is to expose LoongArch kernel BTF-derived layout information to `libbpf`/BPF programs so CO-RE relocations and typed field access can compile against concrete kernel structs.

Important visible symbol groups:
- Network driver and packet path types: `bnx2_*`, `napi_struct`, `sk_buff`, `sock`, `xdp_md`, `xdp_buff`, `bpf_sock*`, `sk_msg*`, `sk_reuseport_*`, `bpf_nf_ctx`.
- Core BPF kernel ABI/types: `bpf_map`, `bpf_map_ops`, `bpf_prog`, `bpf_prog_aux`, `bpf_link`, `bpf_link_ops`, `bpf_verifier_env`, `bpf_reg_state`, `bpf_ctx_convert`, `union bpf_attr`, `bpf_insn`, `bpf_insn_aux_data`, `bpf_ringbuf`, `bpf_struct_ops*`, `btf`, `btf_type`, `btf_record`.
- LoongArch-specific execution context: `user_pt_regs`, `pt_regs`, `bpf_user_pt_regs_t`, `bpf_perf_event_data`.
- Filesystem/storage-heavy ABI surfaces: large `btrfs_*` families, block-layer helpers, `buffer_head`, queue/clock/cgroup structs, plus assorted subsystem structs (`cfg80211_*`, `clk_*`, `cgroup_*`, NFS callback structs).

Dependencies and integration role:
- This header depends on kernel layout stability only through BTF/CO-RE semantics; it encodes offsets, bitfields, unions, zero-length/flexible arrays, and nested subsystem structs exactly as emitted for the target kernel/arch.
- BPF tools include headers like this so probe programs can read fields from live kernel objects (`sk_buff`, `sock`, `task_struct`-adjacent contexts, verifier structures, filesystem metadata) without local kernel headers.
- `bpf_ctx_convert` is especially important: it documents the mapping between program-visible BPF contexts and internal kernel context types across many `BPF_PROG_TYPE_*` variants.

Risks / ABI sensitivity:
- Extremely layout-sensitive: bitfields (`iphdr`, `sk_buff`, many flags structs), anonymous unions, zero-length arrays, and packed structs (`btrfs_*`, `btf_header`, protocol structs) will break consumers if this header and runtime kernel diverge.
- Architecture-specific register structs (`pt_regs`, `user_pt_regs`) are LoongArch-only; cross-arch reuse is unsafe.
- The file exposes internal kernel-only types such as `bpf_verifier_env`, `bpf_prog_aux`, and many filesystem internals. BPF code should treat these as read-only layout references, not stable APIs.
- Massive subsystem breadth increases compile surface and makes it easy to accidentally rely on internal fields that vary across kernel versions.

Study notes:
- Read this as an ABI catalog. Focus on the structs your BPF program actually touches, not the entire file.
- For networking tools, start with `sk_buff`, `sock`, `xdp_*`, `bpf_sock_*`, and `bpf_ctx_convert`.
- For tracing/introspection tools, `pt_regs`, `bpf_perf_event_data`, `bpf_link`, `bpf_prog`, `btf`, and verifier-related structs are the highest-value anchors.
- For storage/filesystem tools, the visible `btrfs_*` ioctl/on-disk/in-memory structs show both user ABI and deep kernel layout, but only the former should be assumed broadly stable.
