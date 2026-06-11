# Research: sources/bpf-next/arch/mips/net/bpf_jit_comp32.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/net/bpf_jit_comp32.c`
- Purpose: 32-bit MIPS eBPF JIT backend. It lowers eBPF ALU/load/store/jump/call/tail-call/atomic instructions into MIPS32 code and builds ABI-correct prologue/epilogue.
- Key symbols/config: `bpf2mips32` maps 64-bit eBPF regs onto MIPS register pairs with endianness-aware `lo()/hi()`. ABI constraints are encoded in `JIT_RESERVED_STACK`, `MIPS_STACK_ALIGNMENT`, `JIT_TCALL_SKIP`, caller/callee register masks, and `JIT_REG_TMP`.
- Dependencies/integration: relies heavily on helpers/macros from `"bpf_jit_comp.h"` (`emit_*`, `push_regs`, `pop_regs`, jump setup/finalization, resource tracking) plus kernel helpers such as `div64_u64`, `atomic_*`, `atomic64_*`, `bpf_jit_get_func_addr`. `build_insn()` is the dispatch point used by the common JIT pipeline.
- Risks/study notes: lots of ISA/ABI corner handling: load delay slots, big-endian return register fixups, verifier-dependent zero-extension, software fallbacks for 64-bit div/mod and atomics, and long-jump handling. Tail-call correctness depends on prologue skip bytes matching emitted entry code exactly.
