# Research: sources/bpf-next/arch/riscv/kernel/probes/uprobes.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/uprobes.c`
RISC-V uprobe backend: classifies software breakpoints, analyzes probed instructions, manages execute-out-of-line state, and handles simulated single-step flow. `is_swbp_insn()` is conditional on `CONFIG_RISCV_ISA_C` because the trap encoding width changes with compressed ISA support; `is_trap_insn()` accepts both `ebreak` and `c.ebreak`.

Key path is `arch_uprobe_analyze_insn()`, which reads the original opcode, computes `insn_size` with `GET_INSN_LENGTH`, and delegates classification to `riscv_probe_decode_insn()`. `arch_uprobe_pre_xol()` / `post_xol()` save and restore `current->thread.bad_cause`, set a sentinel `UPROBE_TRAP_NR`, and move the PC to/from the XOL slot. `arch_uprobe_skip_sstep()` uses `auprobe->api.handler` for simulated instructions. `arch_uprobe_copy_ixol()` copies the probed instruction and appends `__BUG_INSN_32` to emulate a single-step trap.

Integration role is the arch-specific implementation behind generic uprobes. Risks are trap-cause bookkeeping and instruction-size correctness; stale `bad_cause` state would confuse later exception handling. The slot-copy path also depends on icache flushing after patching executable memory.
