# Research: sources/bpf-next/include/soc/arc/arc_aux.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/arc/arc_aux.h`
Provides ARC auxiliary-register access primitives. Under `CONFIG_ARC`, `read_aux_reg`/`write_aux_reg` map to ARC builtins; otherwise stubbed helpers allow cross-build compilation. `READ_BCR` and `WRITE_AUX` macros add size-checked typed access by copying through an `unsigned int`.

Integration role is low-level CPU register access used by ARC SoC support headers. Risks are macro-based type punning, size assumptions, and the deliberate link-time failure path via `bogus_undefined()` when sizes do not match. Study note: this header is mostly portability glue so higher-level ARC headers can compile on non-ARC configs.
