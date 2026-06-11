# Research: sources/bpf-next/arch/riscv/net/bpf_jit_comp32.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/net/bpf_jit_comp32.c`
- Purpose: RV32 BPF JIT backend translating BPF bytecode into RV32G machine code, including prologue/epilogue, ALU, loads/stores, calls, branches, endian ops, and limited atomics.
- Important symbols/config: `bpf2rv32` maps 64-bit BPF virtual regs onto pairs of 32-bit registers or stack slots; helpers like `bpf_get_reg64/32()` and `bpf_put_reg64/32()` materialize stacked regs; `emit_alu_*`, `emit_branch_*`, `emit_bpf_tail_call()`, and `emit_call()` carry most lowering logic.
- Dependencies: shared encoders from `bpf_jit.h`, BPF helper address resolution, verifier metadata such as `verifier_zext`, and kernel structures like `bpf_array` / `bpf_prog`.
- Integration/risk/study notes: the backend emulates 64-bit arithmetic using register pairs, so carry/borrow/shift correctness is the main study area; several ops are explicitly unsupported (`64-bit div/mod`, `8-byte atomics`), and unsupported opcodes return faults rather than silently miscompile.
