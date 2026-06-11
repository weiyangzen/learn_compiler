# Research: sources/bpf-next/kernel/bpf/disasm.c

Source group: `group-003902-7b6d28da16f9`
Grouped report: `Docs/researches/groups/group-003902-7b6d28da16f9_research.md`

## `sources/bpf-next/kernel/bpf/disasm.c`
- Purpose: pretty-printer for BPF instructions, used by disassembly/debugging paths.
- Important symbols: `func_id_str`, `func_id_name()`, opcode-string tables, `print_bpf_insn()`, helpers such as `is_sdiv_smod()`, `is_movsx()`, `is_addr_space_cast()`, `is_mov_percpu_addr()`.
- Configuration/details: understands internal/non-UAPI encodings such as `BPF_NOSPEC`, `BPF_ADDR_SPACE_CAST`, pseudo calls, pseudo kfunc calls, `gotox`, `may_goto`, probe atomic forms, and signed divide/mod markers via `insn->off == 1`.
- Dependencies: `struct bpf_insn_cbs` callbacks from `disasm.h`; `linux/bpf.h` opcode macros; optional symbol/imm reverse-mapping supplied by callers.
- Integration role: converts raw instructions into stable textual form for verifier/JIT/debug output. `allow_ptr_leaks` controls whether immediate pointer-like constants are printed or zeroed.
- Risks: assumes the second half of `ldimm64` is accessible when printing that instruction. Unknown or unsupported encodings print `BUG_*`, which is useful diagnostically but signals table/decoder drift.
- Study notes: this file is a decoder table plus formatting logic; many odd branches correspond to verifier/JIT-only instruction forms rather than user-visible ISA.
