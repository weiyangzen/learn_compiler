# Research: sources/bpf-next/tools/testing/selftests/bpf/disasm.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/disasm.c`
- Purpose: text disassembler/pretty-printer for eBPF instructions, including helpers, pseudo-calls, atomic ops, special mov forms, and address-space casts.
- Important symbols: opcode string tables, `func_id_name()`, `print_bpf_insn()`, helpers like `is_sdiv_smod()`, `is_movsx()`, `is_addr_space_cast()`, and special cases for load/store/jump/call classes.
- Dependencies/integration: pairs with `disasm.h`; uses Linux BPF UAPI opcodes and optional callback hooks for symbol/imm resolution.
- Risks/study notes: correctness is tightly coupled to kernel/UAPI encodings and internal conventions like `BPF_ADDR_PERCPU` or `BPF_ADDR_SPACE_CAST`. It assumes ldimm64 double-insn layout.
