# Research: sources/bpftrace/src/stdlib/include/linux/btf.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/btf.h`
- Purpose: UAPI layout for BTF metadata blobs: header, type records, per-kind payload structs, and helper macros for decoding `info` and integer/member encodings.
- Important symbols: `BTF_MAGIC`, `BTF_VERSION`, `struct btf_header`, `struct btf_type`, `BTF_INFO_KIND/VLEN/KFLAG`, kind enum (`BTF_KIND_*` through `ENUM64`), and trailing-record structs like `btf_enum`, `btf_array`, `btf_member`, `btf_param`, `btf_var`, `btf_var_secinfo`, `btf_decl_tag`, `btf_enum64`.
- Dependencies: `linux/types.h` for fixed-width signed/unsigned ABI types.
- Integration role: central schema for parsing kernel/user BTF sections, including function prototypes, datasecs, tags, and 64-bit enums.
- Risks/study notes: many kinds rely on “struct followed by variable-length payload” conventions, so parsers must branch by `BTF_INFO_KIND()` and `vlen`; `size` vs `type` in `struct btf_type` is overloaded and easy to misuse.
