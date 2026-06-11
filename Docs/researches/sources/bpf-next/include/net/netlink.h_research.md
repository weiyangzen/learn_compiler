# Research: sources/bpf-next/include/net/netlink.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netlink.h`
This is the core netlink helper header for message and attribute parsing, validation, sizing, building, and typed access, plus the `nla_policy` validation DSL and strict/deprecated validation mode wrappers. It is foundational ABI/tooling code, and the biggest study points are the strict-vs-liberal parsing split, nested attribute flag enforcement, 64-bit padding/alignment helpers, and the overloaded `nla_policy` union fields that depend heavily on `.type` and `.validation_type`.
