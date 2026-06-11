# Research: sources/bpf-next/arch/riscv/net/bpf_jit_comp64.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/net/bpf_jit_comp64.c`
- Purpose: RV64 BPF JIT backend with richer lowering support, exception-table fixups for probing loads/stores, trampolines, text patching, atomics, kfunc calls, arena support, and fentry/fexit plumbing.
- Important symbols/config: `regmap` defines BPF-to-RV64 register ABI; `emit_imm()` and `emit_addr()` handle variable/fixed-length constant materialization; `add_exception_handler()` builds per-program BPF extable entries; `__arch_prepare_bpf_trampoline()` emits tracing trampolines; feature probes advertise support for kfunc, ptr_xchg, arena, percpu, fsession.
- Dependencies: generic BPF JIT/trampoline infrastructure, RISC-V text patching, CFI hashes, stop_machine/text mutex infrastructure, exception-table format, and runtime ISA extensions like `ZACAS`, `ZBA`, `ZBB`.
- Integration/risk/study notes: this file mixes normal JIT compilation with live patchable call sites and trampoline generation, so code-size stability and exact offsets are critical; extable fixup packing (`BPF_FIXUP_*`) is ABI-like and sensitive to layout assumptions; arena/probe modes add alternate addressing paths that are easy to miss during review.
