# Research: sources/elfutils/libebl/libebl.h

Source group: `group-004714-ac5f4814affd`
Grouped report: `Docs/researches/groups/group-004714-ac5f4814affd_research.md`

## `sources/elfutils/libebl/libebl.h`
Public-but-explicitly unsupported libebl interface describing backend opening, metadata accessors, naming/validation APIs, note/auxv decoding, unwind hooks, sample-register interfaces, and symbol/section helpers. It is the central contract consumed by libdwfl/libelf-adjacent code; key study points are the non-stable ABI warning, pervasive dependence on backend hook availability, and newly surfaced perf-sample helpers (`ebl_set_initial_registers_sample`, `ebl_sample_perf_regs_mapping`, `ebl_perf_frame_regs_mask`).
