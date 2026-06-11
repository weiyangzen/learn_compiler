# Research: sources/bpf-next/include/linux/genl_magic_func.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/genl_magic_func.h`
Purpose: macro-metaprogramming layer that expands a declarative generic-netlink family description into policies, parsers, ops tables, multicast helpers, skb serializers, and default-value initializers. Key symbols/configuration: heavy redefinition of `GENL_struct`, `GENL_op`, `__field`, `__array`; static `nested_attr_tb[128]`; generated family/ops/mcast registration helpers; optional `GENL_MAGIC_DEBUG`. Dependencies/integration: relies on a separate include file named by `GENL_MAGIC_INCLUDE_FILE`, netlink parsing/serialization APIs, and the struct declarations from `genl_magic_struct.h`. Risks/study notes: this is preprocessor-heavy and DRBD-specific in places (`DRBD_F_*` semantics); global static parse buffer means parsing assumes serialized generic-netlink message handling as stated in the comment.
