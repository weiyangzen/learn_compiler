# Research: sources/bpf-next/net/core/net_namespace.c

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/net_namespace.c`
- Purpose: core network-namespace lifecycle manager, including per-net subsystem registration, generic per-net storage, nsid mappings, cloning, cleanup, and rtnetlink NSID APIs.
- Important symbols/config:
  - Global structures: `pernet_list`, `net_namespace_list`, `net_rwsem`, `pernet_ops_rwsem`, `init_net`.
  - Generic storage: `net_alloc_generic()`, `net_assign_generic()`, `register_pernet_operations()`, `net_generic_ids`.
  - Namespace creation/teardown: `preinit_net()`, `setup_net()`, `copy_net_ns()`, `__put_net()`, `cleanup_net()`, `net_passive_dec()`.
  - NSID management: `alloc_netid()`, `__peernet2id()`, `peernet2id_alloc()`, `get_net_ns_by_id()`, rtnetlink handlers `rtnl_net_newid/getid/dumpid`.
  - Proc-ns hooks under `CONFIG_NET_NS`: `netns_operations`.
- Dependencies:
  - RCU, workqueues, IDR/IDA, namespace core (`ns_common`, proc ns), user namespaces and ucounts, rtnetlink, netns generic storage, optional keys support.
- Integration role: foundational namespace infrastructure every per-net subsystem plugs into via `register_pernet_subsys()` / `register_pernet_device()`.
- Risks:
  - Cleanup ordering is delicate: namespaces are removed from global lists, NSID links are unhashed, pernet exits run in reverse order, then RCU barriers and final frees happen.
  - `pernet_ops_rwsem` and `net_rwsem` have distinct scopes; mixing them incorrectly would corrupt init/exit ordering.
  - Generic storage resizing relies on the rule that once `net->gen->ptr[id]` is published it does not change.
- Study notes:
  - This file is the best place to understand the kernel’s per-net registration contract and reverse-order teardown semantics.
  - The `first_device` split between “subsys” and “device” registrations controls init ordering across namespace bring-up.
