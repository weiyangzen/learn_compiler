## `sources/bcc/libbpf-tools/s390/vmlinux.h` (partial chunk)

**Purpose:** This is a generated `vmlinux.h` fragment for `s390`, exposing kernel BTF-derived type layouts to libbpf/BPF-side code. In this chunk there is no executable logic; the value is ABI shape: struct fields, unions, bitfields, callback signatures, packed wire/control blocks, and cacheline/padding placement.

**Important symbols and configuration visible here:**
- Networking and packet path: `packet_sock`, `packet_ring_buffer`, `page_pool`, `ptr_ring`, `sk_buff`-adjacent helpers, `proto`, `proto_ops`, `raw_sock`, `raw6_sock`, `sctp_*`, `rtnl_*`, `rps_*`.
- Device / bus / driver core: `pci_bus`, `pci_dev`, `pci_driver`, `pci_host_bridge`, `platform_device`, `platform_driver`, `phy_device`, `phy_driver`, `pmu`, `rtc_device`.
- Storage / block / SCSI: `request`, `request_queue`, `rq_qos*`, `scsi_cmnd`, `scsi_device`, `scsi_disk`, `scsi_host_template`, `sg_*`.
- Perf / tracing / BPF-adjacent: `perf_event_attr`, `perf_event`, `perf_buffer`, `perf_event_mmap_page`, `ring_buffer_per_cpu`, `rchan*`, `reuseport_array`, `prog_test_ref_kfunc`.
- Memory / scheduler / RCU: `zone`, `pglist_data`, `scan_control`, `sched_class`, `sched_entity`, `rq`, `root_domain`, `rcu_state`, `rcu_node`, `rcu_data`.
- s390-specific and IBM I/O: `pai*`, `qdio_*`, `qeth_*`, `runtime_instr_cb`, `sclp_*`, `s390_*`, `schib`, `pmcw`, `read_info_sccb`, `read_storage_sccb`.
- Security / SELinux / seccomp: `policydb`, `security_hook_list`, `seccomp_*`, `selinux_*`, `sidtab*`.
- Crypto / keying / signatures: `pkcs7_*`, `public_key*`, `rsa_*`, `shash_*`, `sig_alg`.
- ABI-sensitive annotations: many `__attribute__((packed))`, anonymous unions/structs, flexible arrays (`[0]` style), and dense bitfields.

**Dependencies and integration role:**
- Depends on kernel base types and subsystem enums defined elsewhere in the generated header: `struct sock`, `struct device`, `struct net_device`, `struct sk_buff`, `spinlock_t`, `atomic_t`, `refcount_t`, `enum ...`, etc.
- Serves as the type dictionary used by BPF programs and libbpf CO-RE relocations. The chunk is especially relevant for tools touching packet sockets, perf events, qeth/qdio on s390, scheduler state, storage, or security hooks.
- The heavy presence of driver callback tables (`*_ops`, `*_driver`, `*_class_ops`) shows this header is also a map of kernel extension points, not just data holders.

**Risks / caveats:**
- This file is kernel-version- and arch-specific. Field order, bitfields, padding, and even type presence can drift between kernels.
- `s390` layout matters: packed SCCB/QDIO/control structures and bitfield-heavy registers are particularly fragile if copied into handwritten code or assumed portable.
- Large amounts of `long: 64` padding and cacheline grouping indicate alignment-sensitive layouts; direct field-offset assumptions are risky.
- Flexible arrays and anonymous unions require careful BPF access patterns; some members may exist only conditionally in other kernels.
- This chunk is incomplete, so any interpretation of subsystem usage must stop at layout/ABI, not behavior.

**Study notes:**
- Treat this file as generated ABI metadata, not maintainable source.
- If researching a specific BPF tool, use this chunk to confirm exact field names/types for CO-RE reads, especially around `perf_event`, `page_pool`, `packet_sock`, `request_queue`, `qdio_irq`, `qeth_card`, and `scsi_*`.
- For s390-focused work, the `qdio_*`, `qeth_*`, `sclp_*`, `runtime_instr_cb`, and `read_*_sccb` families are the most architecture-distinct parts of this slice.
- For verifier/relocation safety, prefer stable top-level fields over nested packed bitfields unless the consuming code clearly requires them.
