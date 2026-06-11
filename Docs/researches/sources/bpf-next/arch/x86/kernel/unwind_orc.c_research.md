# Research: sources/bpf-next/arch/x86/kernel/unwind_orc.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/unwind_orc.c`
Purpose: ORC metadata-driven unwinder for x86, including vmlinux, module, BPF JIT, ftrace trampoline, and signal/iret frame support.

- Important symbols: ORC table boundaries `__start_orc_unwind*`, lookup helpers `__orc_find()`/`orc_find()`, fallback entries `orc_fp_entry` and `null_orc_entry`, `unwind_init()`, `unwind_next_frame()`.
- Lookup design: fast block lookup via `orc_lookup[]` for main kernel text, slow binary search for init text, separate module lookup, BPF frame-pointer fallback, and dynamic ftrace trampoline remapping.
- Frame reconstruction: decodes ORC `sp_reg`, `bp_reg`, and `type` (`CALL`, `REGS`, `REGS_PARTIAL`, `END_OF_STACK`) to derive prior `ip/sp/bp` and register frame ownership.
- Dependencies: objtool-generated ORC sections, module arch metadata, BPF/ftrace helpers, stack metadata, `pt_regs` layout, and `CONFIG_MODULES` / `CONFIG_DYNAMIC_FTRACE` / `CONFIG_BPF_JIT`.
- Integration role: primary high-fidelity unwinder when ORC is present; `unwind_init()` validates tables and initializes the fast lookup index.
- Risks: corrupted ORC data disables or degrades unwinding; missing ORC entries fall back to frame-pointer assumptions and mark the unwind unreliable.
- Study notes: focus on `orc_find()` and the `ORC_TYPE_*` cases; that is where build-time metadata becomes concrete runtime stack-walking rules.
