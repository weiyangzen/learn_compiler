# Research: sources/bcc/src/cc/bcc_btf.h

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/bcc_btf.h`
Declarations for the BTF support layer. It defines the vendored `.BTF.ext` structs/APIs and the `ebpf::BTF`/`BTFStringTable` classes used to load adjusted BTF into the kernel and query function/line info or map key/value type IDs. Integration role is to decouple the rest of BCC from libbpf version drift in extended-BTF handling. Study note: `sections_` is stored by reference in `BTF`, signaling tight coupling with loader-produced section metadata.
