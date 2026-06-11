# Research: sources/bpf-next/tools/lib/bpf/nlattr.c

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/nlattr.c`
- Purpose: low-level netlink attribute parsing, validation, and extended-ACK error extraction.
- Important symbols/configuration: attribute min-length table, `libbpf_nla_parse()`, `libbpf_nla_parse_nested()`, `validate_nla()`, and `libbpf_nla_dump_errormsg()`.
- Dependencies: Linux rtnetlink/netlink layout, `nlattr.h`, and internal logging.
- Integration role: shared parser used by `netlink.c` to decode kernel replies safely and consistently.
- Risks: duplicate attributes overwrite earlier ones with only a warning; validation is policy-driven, so missing or weak policies can accept malformed payloads. Extended ACK dumping depends on `NLM_F_ACK_TLVS`.
- Study notes: this file is intentionally small but central; most higher-level netlink logic depends on its attribute indexing and minimal type/length validation.
