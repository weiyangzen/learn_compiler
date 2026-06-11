# Research: sources/bpf-next/net/netfilter/ipset/ip_set_core.c

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_core.c`
- Purpose: `ipset` subsystem core: type registry, per-net set tables, netlink protocol, sockopt compatibility API, extension storage, and kernel-facing add/del/test entry points.
- Important symbols:
  - Global registries/state: `ip_set_type_list`, `ip_set_type_mutex`, `ip_set_ref_lock`, per-net `struct ip_set_net`.
  - Type lifecycle: `ip_set_type_register()`, `ip_set_type_unregister()`, `find_set_type*()`, `load_settype()`.
  - Extension machinery: `ip_set_extensions[]`, `ip_set_elem_len()`, `ip_set_get_extensions()`, `ip_set_put_extensions()`, `ip_set_match_extensions()`.
  - Set lifecycle: `ip_set_create()`, `ip_set_destroy()`, `ip_set_flush()`, `ip_set_rename()`, `ip_set_swap()`.
  - Runtime APIs: `ip_set_test()`, `ip_set_add()`, `ip_set_del()`, `ip_set_get_byname()`, `ip_set_nfnl_get_byindex()`.
  - Userspace protocol: `ip_set_netlink_subsys_cb[]`, dump logic, protocol/type/header/index lookup commands, and `SO_IP_SET` sockopt compatibility handler.
- Dependencies/integration:
  - Uses nfnetlink subsystem `NFNL_SUBSYS_IPSET`, per-net namespaces, x_tables action params, and RCU/spinlock/refcount coordination.
  - Set-type modules plug in through `struct ip_set_type` and `struct ip_set_type_variant`.
  - Netfilter matches/targets reference sets by stable numeric index into `ip_set_list`.
- Risks/constraints:
  - Reference accounting is subtle: `ref` vs `ref_netlink`, plus destroy/rename/swap rules under `ip_set_ref_lock`.
  - Destroy is two-stage for some cases, using `call_rcu`; full teardown also waits on `rcu_barrier()`.
  - Dumping, resizing, and GC are designed to overlap; bugs here would be concurrency bugs rather than simple logic bugs.
  - ABI surface is large: netlink commands, attribute policies, and legacy sockopt interface must remain coherent.
- Study notes: this is the control-plane center of the subsystem. For behavior, follow: create -> type lookup -> per-type `create`; test/add/del -> per-type `kadt/uadt`; list/save -> dump state machine.
