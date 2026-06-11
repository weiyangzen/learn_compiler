# Research: sources/bpf-next/arch/riscv/kernel/probes/simulate-insn.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/simulate-insn.c`
Implements software simulation for a small set of RISC-V instructions used by kprobes/uprobes when executing the original instruction in-place is undesirable. Core helpers `rv_insn_reg_get_val()` and `rv_insn_reg_set_val()` map decoded register indices onto `struct pt_regs`, with architectural `x0` hardwired to zero.

Important symbols are the `simulate_*` entry points: `simulate_jal`, `simulate_jalr`, `simulate_auipc`, `simulate_branch`, and compressed forms `simulate_c_j`, `simulate_c_jr`, `simulate_c_jalr`, `simulate_c_bnez`, `simulate_c_beqz`. They depend on decode macros from `decode-insn.h` and instruction-pointer helpers from the kernel register API. Integration role is as the handler target selected by probe decode logic. Main risk is correctness drift versus ISA semantics: compressed instruction sizes differ (`+2` vs `+4`), signed vs unsigned branch comparisons matter, and register layout assumptions rely on `pt_regs` fields being addressable as a linear GPR array.

Study note: `simulate_c_jr_jalr()` does not clear bit 0 of the target like `simulate_jalr()` does; that may be intentional for compressed semantics in this codepath, but it is worth verifying against the ISA and probe expectations.
