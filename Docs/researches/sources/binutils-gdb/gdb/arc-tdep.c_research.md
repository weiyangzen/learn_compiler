# Research: sources/binutils-gdb/gdb/arc-tdep.c

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/arc-tdep.c`
- This is the main ARC architecture implementation for GDB: register/target-description validation, call/return ABI, breakpoint encoding, prologue analysis, normal and sigtramp unwinding, disassembly glue, longjmp support, and architecture registration.
- A major visible design choice is that internal GDB regnums mirror architectural register numbers; this simplifies instruction/prologue analysis and is reflected in feature tables such as `arc_v1_core_reg_feature`, `arc_v2_core_reg_feature`, and `arc_common_aux_reg_feature`.
- Prologue/unwind logic is the core complexity: `arc_analyze_prologue` symbolically tracks register values (`pv_t`) and stack stores, `arc_is_in_prologue` recognizes specific save/setup patterns including `PUSH`, `STORE`, `SUB`, `MOVE`, and `ENTER_S`, and `arc_make_frame_cache` converts those findings into saved-register addresses for the fallback unwinder.
- Control-flow helpers such as `arc_insn_get_branch_target`, `arc_insn_get_linear_next_pc`, and `arc_write_pc` encode ARC-specific semantics including delay slots, `STATUS32.DE`, `BLINK`, and unsupported `JLI`/`EI` cases.
- `arc_gdbarch_init` wires the entire architecture together: data model, register numbering, dummy call/code hooks, return conventions, DWARF unwind init, fallback unwinders, OSABI-specific overrides, target-description usage, and disassembler CPU-option selection.
- Integration dependencies are broad: libopcodes ARC disassembly, target descriptions, DWARF2 frame code, trad-frame, ELF/BFD machine IDs, OSABI hooks, and ARC feature descriptions from `arch/arc.h`.
- Risks/study notes: several behaviors are heuristic or partial by design, including prologue recognition stopping at the first unknown instruction, no support for GCC millicode save helpers, unsupported `JLI/EI` branch decoding, and a global `arc_disassembler_options` string shared across architectures; this file is the best place to study ARC architectural assumptions and fallback behavior when debug info is absent.
