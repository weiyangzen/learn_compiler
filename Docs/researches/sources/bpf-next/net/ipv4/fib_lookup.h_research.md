# Research: sources/bpf-next/net/ipv4/fib_lookup.h

Source group: `group-004063-848d5b7024cd`
Grouped report: `Docs/researches/groups/group-004063-848d5b7024cd_research.md`

## `sources/bpf-next/net/ipv4/fib_lookup.h`
Purpose: small internal header for IPv4 FIB lookup/semantics code. It defines alias metadata and declares the core semantic helpers shared across FIB source files.

Important symbols/configuration: `struct fib_alias` represents a trie leaf alias with route info pointer, DSCP/type/state/default-order metadata, and offload/trap flags. `FA_S_ACCESSED` plus `fib_alias_accessed()` lazily marks alias use. Prototypes expose `fib_create_info()`, `fib_nh_match()`, `fib_metrics_match()`, `fib_dump_info()`, `rtmsg_fib()`, and `fib_nlmsg_size()`. `fib_result_assign()` sets `res->fi` and primary `nhc` without refcounting, relying on RCU. `fib_props` describes route-type error/scope semantics.

Dependencies: `ip_fib.h`, nexthop APIs, DSCP types, and the implementation files in this directory.

Integration role: establishes the shared contract between trie lookup code and semantic/rtnetlink code. The `fib_alias` fields explain what lookup results can carry beyond a plain `fib_info`.

Risks: `fib_result_assign()` is intentionally refcount-free, so callers must obey RCU/lifetime rules. Alias state and offload flags are shared mutable fields and are updated with minimal synchronization.

Study notes: keep this header handy when reading `fib_semantics.c`; it defines the data model that many otherwise opaque helper signatures manipulate.
