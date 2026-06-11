# Research: sources/bpf-next/arch/riscv/net/bpf_jit.h

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/net/bpf_jit.h`
- Purpose: shared RISC-V BPF JIT definitions: register numbering, JIT context/data structures, instruction encoders, compressed-instruction helpers, extension-aware emitters, and backend function declarations.
- Important symbols/config: `rv_jit_context` tracks emitted insns, offsets, extable fixups, stack size, and arena/user VM bases; `emit()`/`emitc()` append 32-bit or compressed instructions; `rv_*` and `rvc_*` helpers encode raw instructions; `emit_*` wrappers opportunistically use RVC/ZBA/ZBB/ZACAS.
- Dependencies: generic BPF headers plus runtime extension checks via `riscv_has_extension_likely`; `__riscv_xlen` gates RV64-only helpers.
- Integration/risk/study notes: this header encodes much of the backend ABI and code-size policy; offset calculations use halfword counts (`u16 *insns`), so branch-range bugs are easy to introduce; compressed instruction eligibility checks are central to convergence in later passes.
