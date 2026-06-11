# Research: sources/bpf-next/tools/net/ynl/lib/ynl-priv.h

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/ynl/lib/ynl-priv.h`
Internal YNL C runtime header for netlink message construction/parsing and generated-code glue. Important symbols: policy/parse enums and structs (`ynl_policy_attr`, `ynl_policy_nest`, `ynl_parse_arg`), dump/notification list layouts, request/dump state structs, many inline netlink header/attribute accessors/builders, overflow guard via `nlmsg_pid` reuse, and signed/unsigned attr getters/setters including variable-width `uint/sint`. Integration role: ABI-like internal contract between hand-written YNL runtime and generated `*-user.c` code. Risks/study notes: depends on netlink struct definitions from external headers, uses `nlmsg_pid` as a scratch buffer-length field before send, alignment/pointer arithmetic must stay exact, and validators/parsers assume attribute-length correctness before typed access.
