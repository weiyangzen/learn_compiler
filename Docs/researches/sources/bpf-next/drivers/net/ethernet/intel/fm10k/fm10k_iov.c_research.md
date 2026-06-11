# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_iov.c

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_iov.c`
- Purpose: SR-IOV PF-side orchestration for fm10k, including VF mailbox handling, VF reset/resource lifecycle, SR-IOV enable/disable, VF MAC/VLAN/bandwidth ndo operations, and VF stats aggregation.
- Important symbols: mailbox handlers `fm10k_iov_msg_queue_mac_vlan`, `fm10k_iov_msg_error`, dispatch table `iov_mbx_data`; event processors `fm10k_iov_event` and `fm10k_iov_mbx`; lifecycle helpers `fm10k_iov_suspend`, `fm10k_iov_resume`, `fm10k_iov_alloc_data`, `fm10k_iov_free_data`, `fm10k_iov_configure`, `fm10k_iov_disable`; ndo entry points `fm10k_ndo_set_vf_mac`, `_set_vf_vlan`, `_set_vf_bw`, `_get_vf_config`, `_get_vf_stats`.
- Dependencies: PF/VF headers, mailbox/TLV helpers, PCI SR-IOV APIs, RCU, interface mailbox/macvlan queues, MAC ops for VLAN/LPORT/DGLORT configuration, and VF info state fields such as `pf_vid`, `sw_vid`, `vf_flags`, `glort`, `rate`.
- Integration role: implements the PF control plane for virtual functions. It validates VF requests, rate-limits mailbox pressure via queued MAC/VLAN updates, assigns hardware resources on resume, and translates admin ndo calls into VF reconfiguration.
- Concurrency model: `iov_data` is RCU-protected; per-interface mailbox operations use `mbx_lock`; some paths intentionally process switch-manager mailbox traffic first to avoid starvation and hardware mailbox exhaustion.
- Risks: mailbox-driven MAC/VLAN handling mixes guest requests, PF administrative policy, and switch-manager backpressure. Bugs here could leak VLAN reachability, mis-handle locked MACs, or starve specific VFs; the `next_vf_mbx` round-robin pointer is the fairness mechanism.
- Another notable risk: `fm10k_mask_aer_comp_abort` intentionally downgrades PCIe error reporting because mis-owned VF queue reads can trigger completer aborts; that is a hardware/virtualization containment workaround with platform-level implications.
- Study notes: start with `fm10k_iov_configure`/`resume` for resource setup, then follow VF request flow through `fm10k_iov_mbx` into `fm10k_iov_msg_queue_mac_vlan`. The distinction between `pf_vid` and `sw_vid` is important for understanding VLAN policy.
