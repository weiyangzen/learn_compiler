# Research: sources/bpf-next/security/apparmor/include/label.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/label.h`
Purpose: core label/proxy/set data structures, iteration macros, refcounting helpers, merge/build helpers, and label parsing/printing APIs.

Important symbols/configuration: `struct aa_label`, `struct aa_proxy`, `struct aa_labelset`; traversal macros like `label_for_each*` and `fn_for_each*`; newest/stale/refcount helpers; formatting/parsing APIs; subset/merge operations.

Dependencies/integration: foundational to nearly every AppArmor subsystem: files, domains, audit, namespaces, sockets, policy replacement.

Risks: heavy macro abstraction hides control flow and error propagation; stale-label indirection through proxies is subtle; many helpers assume lock or RCU context discipline.

Study notes: understand `FLAG_STALE`, `proxy->label`, `aa_get_newest_label()`, and the `fn_label_build*` macros before reading higher-level transition code.
