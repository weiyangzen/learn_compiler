# Research: sources/binutils-gdb/gdb/rl78-tdep.c

Source group: `group-000349-e24019222531`
Grouped report: `Docs/researches/groups/group-000349-e24019222531_research.md`

## `sources/binutils-gdb/gdb/rl78-tdep.c`
Purpose: RL78 target-dependent GDB implementation covering register modeling, pseudo-register banking, prologue analysis/unwinding, pointer/address semantics for segmented code/data, breakpoints, dummy calls, and return-value ABI handling.

Important symbols/configuration:
- Large local register enum models raw banked 8-bit registers, SFRs, and many pseudo-register views: current-bank byte registers (`X`..`H`), 16-bit pairs (`AX`..`HL`), per-bank aliases, and hidden pointer-typed register-pair variants.
- `rl78_gdbarch_tdep` caches ELF multilib flags plus architecture-specific scalar/pointer/PSW types.
- `rl78_psw_type` builds a flags type for PSW bit decoding.
- `rl78_prologue` stores frame-size/prologue-end and per-register save offsets; `rl78_analyze_prologue` simulates prologue effects using decoded RL78 opcodes plus `pv_area`.
- Address helpers `rl78_make_instruction_address` / `rl78_make_data_address` normalize code vs data address spaces.
- Two register-name tables exist: full RL78 and G10 variant, selected via ELF flag `E_FLAG_RL78_G10`.

Dependencies:
- Uses opcode decoder `rl78_decode_opcode` from `opcode/rl78.h`.
- Relies on `prologue-value` symbolic execution (`pv_t`, `pv_area`) for unwind inference.
- Consumes ELF flags from `elf/rl78.h` / `elf-bfd.h`.
- Integrates with GDB frame, regcache, DWARF, dummy-call, and breakpoint abstractions.

Integration role:
- Maps RL78’s banked-register hardware model into a much richer cooked-register model that GDB expressions and DWARF can use.
- Adapts segmented address semantics so function pointers/code addresses stay 24-bit-clean while data pointers are forced into the data region.
- Provides a fallback unwinder based on prologue decoding after DWARF unwinders.

Risks:
- Pseudo-register access depends on PSW bank bits; incorrect PSW state means “current bank” pseudo-registers resolve to the wrong raw registers.
- Prologue analysis recognizes a narrow instruction subset; unusual compiler output or hand-written assembly may unwind poorly.
- Return-value handling is highly ABI-specific and contains a G10 special path using fixed memory addresses instead of registers.
- Hidden pointer-typed pseudo-registers are intentionally unnamed; any regnum misuse here would surface confusing behavior in DWARF/expression evaluation.

Study notes:
- Read register enums and `rl78_pseudo_register_read/write` together; that is the core of the RL78 banked-register abstraction.
- `rl78_analyze_prologue` is compact but important: it symbolically tracks SP, register saves, and frame setup from real decoded instructions.
- `rl78_pointer_to_address` is the clearest visible expression of RL78’s split code/data address model.
