# Research: sources/bpf-next/net/netfilter/nf_conntrack_helper.c

Source group: `group-004108-673b06336b20`
Grouped report: `Docs/researches/groups/group-004108-673b06336b20_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_helper.c`
- Purpose: generic conntrack-helper infrastructure: helper registry, helper/NAT-helper module lifetime management, helper extension attachment, expectation callback registry, and unregister cleanup.
- Important symbols/config: global registry state `nf_ct_helper_hash`, `nf_ct_helper_hsize`, `nf_ct_helper_count`; lookup helpers `__nf_conntrack_helper_find`, `nf_conntrack_helper_try_module_get`; NAT-helper side registry `nf_ct_nat_helpers`; extension attach `nf_ct_helper_ext_add`; registration APIs `nf_conntrack_helper_register`, `nf_conntrack_helpers_register`, `nf_conntrack_helper_unregister`; helper initializer `nf_ct_helper_init`.
- Dependencies: conntrack core/extension/expect layers, RCU list primitives, module loader/refcounting, netfilter logging (`nf_log_packet`), and global locks like `nf_conntrack_expect_lock`.
- Integration role: central control plane for protocol helpers such as H.323/IRC/NetBIOS; mediates both automatic helper assignment and explicit helper use from other subsystems.
- Risks: helper uniqueness rules are subtle because they mix name-based and tuple-based collision checks; unregister path relies on RCU grace periods plus expectation/conntrack sweeps to detach stale references; helper hash sizing is runtime-initialized and callers must tolerate `-ENOENT` before init.
- Study notes: read `nf_ct_helper_init` and `nf_conntrack_helper_register` together to understand naming/port semantics, then `__nf_ct_try_assign_helper` to see how helpers become attached to live conntracks.
