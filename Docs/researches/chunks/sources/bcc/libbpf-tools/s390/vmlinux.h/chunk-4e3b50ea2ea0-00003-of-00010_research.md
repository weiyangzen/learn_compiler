## `sources/bcc/libbpf-tools/s390/vmlinux.h`

This chunk is a generated kernel type header, not handwritten logic. Its purpose is to expose the exact s390 kernel data layouts needed by BPF/libbpf tooling, especially for CO-RE field access and verifier-visible context types. The visible region is dominated by kernel ABI/type descriptions for BPF internals, networking, block I/O, crypto, audit, and Btrfs.

Important symbols in this slice:
- BPF UAPI and runtime: `union bpf_attr`, `struct bpf_map`, `bpf_map_ops`, `bpf_prog`, `bpf_prog_aux`, `bpf_link`, `bpf_link_ops`, `bpf_verifier_env`, `bpf_verifier_state`, `bpf_reg_state`, `bpf_ctx_convert`, `bpf_ringbuf`, `bpf_htab`, `bpf_array`, `bpf_dtab`, `bpf_local_storage_map`, `bpf_struct_ops_map`, `bpf_trampoline`, `bpf_iter_*`, `btf`, `btf_type`, `btf_record`.
- BPF program context/kernel bridge types: `sk_buff`, `xdp_md`, `xdp_buff`, `bpf_sock`, `bpf_sock_addr`, `bpf_sock_ops`, `sk_msg_md`, `bpf_flow_keys`, `bpf_perf_event_data`, `bpf_sysctl`, `bpf_sockopt`, `bpf_sk_lookup`.
- Core kernel objects commonly traced from BPF: `file`, `inode`, `address_space`, `bio`, `sock`, `sock_common`, `scatterlist`, `iov_iter`.
- Block layer and storage: `bio`, `bio_set`, `blk_mq_*`, `block_device`, `backing_dev_info`, `blk_crypto_*`.
- Filesystem-heavy region: extensive `btrfs_*` on-disk, ioctl, transaction, extent, block-group, root, inode, and workqueue structs.
- s390/arch-specific types visible here: `arch_uprobe`, `arch_vdso_time_data`, `ap_card`, `ap_queue`, `airq_*`, `iucv_message`, plus s390 crypto/AP bus data.

Dependencies and integration role:
- Depends on kernel BTF/type extraction matching one specific s390 kernel build.
- Consumed at compile time by libbpf/BCC-style programs that need stable field names while letting CO-RE relocate offsets.
- The `bpf_ctx_convert`, `bpf_verifier_*`, and `btf_*` families are especially important for tools that inspect or attach to many BPF program types.

Risks:
- Extremely version-sensitive: offsets, bitfields, unions, and even field existence can change across kernels.
- Architecture-specific: this `s390` header should not be treated as portable to x86/arm.
- Packed structs and bitfields (`__attribute__((packed))`, many flag bitfields) are easy to misuse if code assumes natural alignment.
- This is a partial chunk only; relationships are visible, but not the surrounding typedefs/macros/enums that may be required to interpret some fields precisely.

Study notes:
- If the research target is BPF, focus first on `union bpf_attr`, `bpf_map`/`bpf_prog`/`bpf_link`, `bpf_verifier_env`, and `btf*`; they define the user/kernel API, object model, verifier state machine, and CO-RE metadata surface.
- If the target is storage tracing, the useful anchors are `bio`, `blk_mq_*`, `block_device`, and the large `btrfs_*` cluster.
- Because this file is generated layout metadata, the main value is understanding field names, nesting, and subsystem boundaries, not control flow.
