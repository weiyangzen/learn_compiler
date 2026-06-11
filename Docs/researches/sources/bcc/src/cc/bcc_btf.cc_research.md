# Research: sources/bcc/src/cc/bcc_btf.cc

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_btf.cc`
Implements BTF and `.BTF.ext` parsing/loading, including a vendored parser for extended BTF metadata and BCC-specific fixups. Major pieces are the `btf_ext_vendored` helpers that validate/relocate func/line/core-relo records, `BTFStringTable`, and `ebpf::BTF`, which sanitizes unsupported BTF kinds, injects missing source lines for remapped files, loads BTF into the kernel, and exposes map type-ID lookup. Dependencies are libbpf BTF APIs, Linux BTF structs, byte swapping, and `sec_map_def`. Risks include manual binary-section mutation, assumptions about LLVM-generated `.BTF` layout, and failure handling via error-pointer conventions mirrored from libbpf.
