# Research: sources/bpf-next/arch/powerpc/include/asm/probes.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/probes.h`
Purpose: shared helpers for probe/kprobe style instrumentation on PowerPC.

Important symbols/configuration: `BREAKPOINT_INSTRUCTION` is `PPC_RAW_TRAP()`, trap-detection macros (`IS_TW`, `IS_TD`, `IS_TDI`, `IS_TWI`), `is_trap()`, `MSR_SINGLESTEP`, `can_single_step()`, and `enable_single_step()`.

Dependencies: disassembler helpers `get_op()`/`get_xop()`, opcode constants from `ppc-opcode.h`, and register/MSR/SPRN definitions.

Integration role: classifies instructions unsafe for software single-step emulation and programs per-task return MSR/debug registers for stepping across probes.

Risks: `can_single_step()` is whitelist-by-exclusion on opcode families, so newly introduced control-flow/system instructions could be missed; advanced debug register mode also masks `MSR_CE`, affecting exception behavior.

Study notes: on PPC64, both immediate and register-form trap instructions are treated as non-single-step-safe; BookE advanced debug uses `DBCR0_IC|DBCR0_IDM`.
