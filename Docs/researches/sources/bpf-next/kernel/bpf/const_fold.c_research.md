# Research: sources/bpf-next/kernel/bpf/const_fold.c

Source group: `group-003901-5f14c9575b43`
Grouped report: `Docs/researches/groups/group-003901-5f14c9575b43_research.md`

## `sources/bpf-next/kernel/bpf/const_fold.c`
- Purpose: verifier optimization pass that computes per-instruction constant-register facts and then prunes statically dead conditional branches.
- Important symbols: `enum const_arg_state` tracks constant, unknown, map pointer, map value, and subprog pointer states; `const_reg_xfer()` is the transfer function over one instruction; `const_reg_join()` merges predecessor facts conservatively, degrading mismatches to `UNKNOWN`.
- Analysis flow: `bpf_compute_const_regs()` iterates to a fixed point in reverse postorder over CFG successors from `bpf_insn_successors()`, then writes compact masks and 32-bit-fit values into `env->insn_aux_data[].{const_reg_mask,const_reg_map_mask,const_reg_subprog_mask,const_reg_vals}`.
- Branch pruning: `eval_const_branch()` evaluates a subset of conditional jump opcodes; `bpf_prune_dead_branches()` rewrites constant-outcome conditional jumps into `BPF_JMP_A(...)`, skips `may_goto`, and recomputes postorder because CFG edges changed.
- Risks/study notes: only constants that fit in `u32` are exported to aux data, so some 64-bit constants remain unrecorded for later consumers; map-value reads are only folded for direct-read-capable readonly maps and explicitly exclude `BPF_MAP_TYPE_INSN_ARRAY`; instruction semantics handled here are selective, so unsupported ALU ops quickly collapse facts to unknown.
