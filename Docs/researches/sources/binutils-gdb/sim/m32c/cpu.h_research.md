# Research: sources/binutils-gdb/sim/m32c/cpu.h

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/cpu.h`
Core public header for the hand-written M32C/R8C minisim. It defines CPU-family selectors (`CPU_R8C`, `CPU_M16C`, `CPU_M32CM`, `CPU_M32C`), register-bank/state structs (`reg_bank_type`, `regs_type`), flag bits, the `reg_id` enum, step-result encoding macros, and the major execution/decode/register APIs. Dependencies flow outward to almost every `sim/m32c` source file. Study note: this header exposes a very global-state architecture (`regs`, `addr_mask`, `decode_opcode`, `step_result`), so most simulator behavior is coordinated through shared globals rather than opaque simulator objects.
