# Research: sources/binutils-gdb/gas/config/xtensa-istack.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/xtensa-istack.h`
Xtensa instruction-stack header: it defines tokenized instruction objects (`TInsn`), a bounded instruction stack (`IStack`), and bundled VLIW instructions (`vliw_insn`) used before final encoding/relaxation. Important fields are `extra_arg`, `subtype`, `literal_space`, `literal_frag`, and per-slot buffers, which show that parsing, TLS handling, literal placement, and relaxation all share this structure. Risks are fixed-size limits (`MAX_ISTACK`, `MAX_INSN_ARGS`), multi-pass field ownership, and an implicit dependency on `enum xtensa_relax_statesE` that is not declared in this header itself, so include ordering matters.
