# Research: sources/bpf-next/tools/include/uapi/linux/btf.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/btf.h`
Purpose: Binary Type Format UAPI, defining the on-disk/in-memory encoding for BTF metadata. Important symbols include `BTF_MAGIC`, `BTF_VERSION`, `struct btf_header`, `struct btf_type`, kind enums (`BTF_KIND_*`), and many layout helpers such as `BTF_INFO_KIND`, `BTF_INT_ENCODING`, and `BTF_MEMBER_BIT_OFFSET`; it depends only on `linux/types.h`. Integration role: this is the central schema for BTF producers/parsers, including type sections, string sections, layout sections, and kind-specific trailing records (`btf_enum`, `btf_member`, `btf_var_secinfo`, `btf_enum64`, etc.). Risks/study notes: this ABI is dense and offset-driven, so parsing bugs usually come from misreading `info`/`vlen`/`kind_flag`, assuming the wrong trailing record for a kind, or ignoring newer kinds like `DECL_TAG`, `TYPE_TAG`, and `ENUM64`.
