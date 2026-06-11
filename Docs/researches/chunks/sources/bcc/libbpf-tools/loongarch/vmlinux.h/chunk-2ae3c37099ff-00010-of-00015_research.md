## `sources/bcc/libbpf-tools/loongarch/vmlinux.h` (partial chunk)

**Purpose**
This is a generated kernel type header for the LoongArch target, exposing BTF-derived struct/union layouts to BPF/libbpf tooling. The visible chunk is not executable logic; it is ABI surface: field order, bitfields, flexible arrays, packed records, and ops-table signatures that BPF programs may rely on for CO-RE field access.

**Important symbols / configuration**
Visible definitions span many kernel subsystems, which is the main signal here:
- USB/host controller: `ohci_hcd`, `ohci_regs`, `ohci_roothub_regs`
- OverlayFS: `ovl_*` family such as `ovl_fs`, `ovl_inode`, `ovl_entry`, `ovl_fh`
- 9P: `p9_client`, `p9_conn`, `p9_req_t`, `p9_trans_module`
- Packet sockets / networking rings: `packet_sock`, `packet_fanout`, `packet_ring_buffer`, `tpacket_*`
- Memory/page management: `page_pool`, `page_pool_params*`, `zone`, `pglist_data`, `scan_control`
- PCI / platform / reset / regmap: `pci_dev`, `pci_driver`, `pci_host_bridge`, `platform_device`, `platform_driver`, `reset_control*`, `regmap*`
- PHY / phylink: `phy_device`, `phy_driver`, `phylink`, `phylink_mac_ops`, `phylink_pcs_ops`
- Perf / PMU tracing: `perf_event_attr`, `perf_event`, `perf_buffer`, `pmu`
- Procfs / pid / namespaces: `proc_dir_entry`, `proc_ops`, `proc_inode`, `pid`, `pid_namespace`
- Scheduler / RCU: `rq`, `sched_class`, `sched_entity`, `rcu_state`, `rcu_node`, `rcu_data`
- RPC/RDMA/RDS: `rpc_clnt`, `rpc_xprt`, `rdma_cm_id`, `rds_connection`, `rds_message`
- Storage / transport / driver models: `request`, `request_queue`, `sas_task`, `sas_ha_struct`, `power_supply`, `rtc_device`, `pwm_chip`

Patterns worth noting:
- Heavy use of callback tables (`*_ops`, `*_driver`, `*_function_template`) means these structs encode kernel interface contracts, not just data.
- Many flexible arrays (`foo[0]`) and packed records (`__attribute__((packed))`) are ABI-sensitive.
- Numerous bitfields (`unsigned int ...: 1`, etc.) make layout/compiler/arch details important for readers.

**Dependencies**
- Depends on the broader generated `vmlinux.h` type graph: many referenced types are only forward-declared in this chunk (`struct net_device`, `struct device`, `struct bpf_prog`, `struct task_struct`, etc.).
- Depends on kernel configuration and exact kernel build that produced the BTF. Presence of types such as `phylink`, `page_pool`, `perf_event`, `rpc_xprt`, `rds_*` reflects enabled subsystems/features in that kernel.
- LoongArch-specific ABI matters for alignment and some user-visible structs like `sigcontext`, `ucontext`, `plt_entry`.

**Integration role**
In `libbpf-tools`, this file is typically included by BPF C sources so CO-RE relocations can resolve kernel field offsets/types at build/load time. The chunk is especially relevant for tracing tools that inspect:
- networking (`packet_sock`, `page_pool`, `phy_device`, `phylink`, `rpc_xprt`, `rds_*`)
- storage/block (`request`, `request_queue`, `sas_*`)
- scheduling/perf (`rq`, `sched_entity`, `perf_event`)
- filesystem/proc (`ovl_*`, `proc_*`, `pid_*`)

**Risks**
- Version drift: any BPF code that assumes a field exists or has stable semantics can break across kernel versions despite CO-RE handling offsets.
- Bitfields, packed structs, and flexible arrays are fragile to interpret manually and easy to misuse in BPF.
- This header is architecture- and kernel-build-specific; copying assumptions to another arch or kernel is unsafe.
- The chunk is partial and ends mid-`scrub_stripe`, so no complete-file guarantees should be inferred from what is shown.

**Study notes**
- Treat this file as generated ABI metadata, not handwritten subsystem design.
- For research, focus on the specific structs a tool reads, then trace only the fields actually accessed.
- Ops tables (`pci_ops`, `phy_ops`, `proc_ops`, `rpc_xprt_ops`, `sched_class`) are useful landmarks for subsystem boundaries and kernel callback flow.
- Flexible-array and union-heavy structs here often represent wire formats, variable-length kernel objects, or per-subsystem extensibility points.
