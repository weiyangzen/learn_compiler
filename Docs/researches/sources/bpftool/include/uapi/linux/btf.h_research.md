# Research: sources/bpftool/include/uapi/linux/btf.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/include/uapi/linux/btf.h`
- Purpose: UAPI definition of BTF binary format: header, type records, auxiliary record layouts, kind enums, and accessor macros.
- Important symbols: `struct btf_header`, `struct btf_type`, `BTF_INFO_KIND/VLEN/KFLAG`, `BTF_KIND_*`, integer/bitfield helpers, `struct btf_member`, `struct btf_param`, `struct btf_var_secinfo`, `struct btf_decl_tag`, `struct btf_enum64`.
- Dependencies: includes `<linux/types.h>` only; layout is consumed directly by libbpf and bpftool.
- Integration role: central ABI for `src/btf.c` and `src/btf_dumper.c`; those files interpret members, enums, decl tags, func prototypes, datasecs, and type/tag chains according to these definitions.
- Risks: packed binary layout and bitfield semantics are correctness-critical. The `info` field multiplexes kind/vlen/flags, so mistakes in masking shift output or type traversal badly. Enum64 and decl-tag support matter for newer kernels.
- Study notes: note the split between `size` and `type` in `struct btf_type`, and that many kinds append variable-length payloads immediately after the base struct.
