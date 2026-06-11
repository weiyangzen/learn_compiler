# Research: sources/bpf-next/kernel/auditfilter.c

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/kernel/auditfilter.c`
- Purpose: audit rule parsing, validation, insertion/removal, serialization back to userspace, and runtime filtering for non-syscall/global filter lists.
- Important symbols/config: global `audit_filter_list[]`, `audit_rules_list[]`, and `audit_filter_mutex`; rule translation via `audit_data_to_entry()` / `audit_krule_to_data()`; insertion/removal via `audit_add_rule()` / `audit_del_rule()`; listing via `audit_list_rules_send()`; runtime checks via `audit_filter()`. It also manages syscall-class expansion with `audit_register_class()` and rule update-on-LSM-policy-change via `audit_update_lsm_rules()`.
- Dependencies: audit core, watch/tree/exe helpers, RCU, LSM rule APIs, netlink reply helpers, namespace/socket headers, and inode-hash infrastructure.
- Integration role: this is the policy engine that connects userspace rule definitions to kernel-resident rule structures, including watch/tree/exe side structures. `audit.c` delegates `AUDIT_ADD_RULE`, `AUDIT_DEL_RULE`, and `AUDIT_LIST_RULES` here.
- Risks: parser validity is broad but field-specific; many combinations are rejected only here. Rules with watches/trees/exe marks allocate side objects that must be unwound carefully on error. Runtime `audit_filter()` only handles a subset of field types relevant to list-based filtering shown here; other matching paths are elsewhere.
- Study notes: useful reading order is `audit_to_entry_common()` -> `audit_data_to_entry()` -> `audit_add_rule()` -> `audit_filter()`. Also note the split between `audit_rules_list` for ordered admin views and `audit_filter_list` / inode hash buckets for runtime matching.
