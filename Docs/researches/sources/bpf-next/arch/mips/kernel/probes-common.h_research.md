# Research: sources/bpf-next/arch/mips/kernel/probes-common.h

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/probes-common.h`
Purpose: Shared helpers for instruction-decoding logic used by MIPS probe facilities.

Important symbols/configuration: Declaration of `__insn_is_compact_branch`, inline `__insn_has_delay_slot()` with opcode/function decoding. Includes Octeon-specific alternate encodings under `CONFIG_CPU_CAVIUM_OCTEON`.

Dependencies/integration: Uses `union mips_instruction` layouts from `asm/inst.h`; likely consumed by kprobes/uprobes logic elsewhere.

Risks: Instruction decode tables are architecture-encoding sensitive; compact-branch handling is split between declaration and this inline helper, so callers need both concepts straight.

Study notes: Delay-slot classification is explicit and opcode-driven; good reference when understanding probe safety on classic MIPS control flow.
