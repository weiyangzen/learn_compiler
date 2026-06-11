# Research: sources/bpf-next/lib/nlattr.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/nlattr.c`
Purpose: core netlink attribute validation, parsing, copying, comparison, and skb attribute construction helpers exported to the kernel.
Important symbols: `nla_attr_len[]`/`nla_attr_minlen[]` encode fixed/min payload sizes; `validate_nla()`, `__nla_validate_parse()`, `__nla_validate()`, and `__nla_parse()` are the main policy engines; `MAX_POLICY_RECURSION_DEPTH` bounds nested-policy recursion; string/memory helpers (`nla_strscpy`, `nla_strdup`, `nla_memcpy`, `nla_memcmp`, `nla_strcmp`) and skb writers/reservers under `CONFIG_NET` provide the public utility layer.
Dependencies: `struct nla_policy`, `netlink_ext_ack`, `nla_*` accessors/macros, `sk_buff`, byte-order helpers, and ratelimited logging from netlink/core headers.
Integration role: this is the enforcement point for attribute shape and semantic constraints before higher-level netlink families consume payloads; it also centralizes buffer layout rules when composing messages.
Risks: strictness is flag-driven, so callers choosing weaker `validate` bits may accept malformed legacy input; nested parsing depends on correct `nested_policy`/`len`; `NLA_UNSPEC` behavior changes with `NL_VALIDATE_UNSPEC`; warnings preserve compatibility for wrong fixed lengths instead of always failing.
Study notes: follow `validate_nla()` by `pt->type` and `pt->validation_type`; note how binary length warnings differ from hard failures; the exported skb helpers are split into unchecked `__nla_*` and checked `nla_*` variants.
