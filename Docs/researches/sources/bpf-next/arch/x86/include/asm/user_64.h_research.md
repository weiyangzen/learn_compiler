# Research: sources/bpf-next/arch/x86/include/asm/user_64.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/user_64.h`
Purpose: native 64-bit user/core-dump register and FPU layout definitions.

Important symbols/configuration: defines 64-bit `user_i387_struct`, `user_regs_struct`, and top-level `struct user`, including extra `error_code` and `fault_address` fields in the 64-bit `struct user`. The FPU struct matches AMD’s 64-bit FXSAVE-format interpretation.

Dependencies/integration: included through `asm/user.h` on non-32-bit builds. Consumed by ptrace, coredumps, and debugging tools.

Risks/study notes: again ABI-sensitive; any layout drift would break tooling. Segment/base register ordering is explicit and not interchangeable with internal `pt_regs` layout.
