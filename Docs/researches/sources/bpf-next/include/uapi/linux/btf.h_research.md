# Research: sources/bpf-next/include/uapi/linux/btf.h

Source group: `group-003867-5f56a603ebe5`
Grouped report: `Docs/researches/groups/group-003867-5f56a603ebe5_research.md`

## `sources/bpf-next/include/uapi/linux/btf.h`
Defines the BPF Type Format binary schema: file header (`struct btf_header`), common type record (`struct btf_type`), kind enum, and all kind-specific trailing record shapes (`btf_enum`, `btf_array`, `btf_member`, `btf_param`, `btf_var`, `btf_enum64`, etc.). Critical configuration is encoded in bitfields/macros such as `BTF_MAGIC`, `BTF_INFO_KIND/VLEN/KFLAG`, integer encoding macros, and max bounds (`BTF_MAX_*`), plus the newer `layout_off/layout_len` and `struct btf_layout` section. It depends only on `linux/types.h` and serves as the ABI between kernel BTF loaders, libbpf, pahole-generated blobs, and any BTF-aware tooling. Main risks are version/feature drift and misparsing trailing variable-length payloads, especially for kinds gated by `kind_flag` or newer kinds like `DECL_TAG`, `TYPE_TAG`, and `ENUM64`.
