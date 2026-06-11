# Research: sources/bpf-next/tools/lib/bpf/nlattr.h

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/nlattr.h`
- Purpose: declarations and inline helpers for constructing and parsing netlink attributes/messages.
- Important symbols/configuration: `enum` libbpf NLA types, `struct libbpf_nla_policy`, `struct libbpf_nla_req`, iterator macro `libbpf_nla_for_each_attr`, accessor helpers like `libbpf_nla_getattr_u32()`, and builders `nlattr_add()`, `nlattr_begin_nested()`, `nlattr_end_nested()`.
- Dependencies: Linux netlink/rtnetlink/genetlink headers and libc string/errno.
- Integration role: provides the compact request buffer format and helper API used throughout `netlink.c`.
- Risks: `struct libbpf_nla_req` has a fixed 128-byte payload buffer, so larger composed messages fail with `-EMSGSIZE`. The accessors assume correct type/length validation happened earlier.
- Study notes: this header exposes the exact message-building model used here: a stack-allocated request object with incremental aligned attribute appends and explicit nested-attribute framing.
