# Research: sources/bpftool/src/kernel/bpf/disasm.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/kernel/bpf/disasm.c`
- Purpose: textual disassembler for eBPF bytecode itself, separate from native JIT disassembly. It converts `struct bpf_insn` sequences into human-readable pseudo-assembly.
- Important symbols/config: lookup tables (`func_id_str`, `bpf_class_string`, `bpf_alu_string`, `bpf_jmp_string`, etc.) define the textual vocabulary; `print_bpf_insn()` is the main formatter and handles many kernel-internal encodings like signed div/mod markers, `movsx`, `BPF_ADDR_SPACE_CAST`, per-CPU address moves, atomics, and pseudo-calls.
- Dependencies/integration: paired with `disasm.h`; uses optional callbacks in `struct bpf_insn_cbs` to resolve call names and immediates from higher-level context; depends directly on Linux BPF opcode macros/types.
- Risks/study notes: several paths assume caller guarantees around instruction pairing, especially `ldimm64`; textual tables must stay synchronized with evolving opcode/helper spaces; this file knowingly formats non-UAPI/internal encodings, so it is tightly coupled to kernel-side semantics rather than stable user ABI alone.
