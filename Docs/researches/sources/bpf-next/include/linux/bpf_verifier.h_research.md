# Research: sources/bpf-next/include/linux/bpf_verifier.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf_verifier.h`
- Purpose: internal verifier state/model header defining register, stack, CFG, SCC, logging, and auxiliary instruction metadata used by BPF verification and fixup passes.
- Important symbols/configuration:
  - Numeric limits: `BPF_MAX_VAR_OFF`, `BPF_MAX_VAR_SIZ`, `TMP_STR_BUF_LEN`, `INSN_BUF_SIZE`, `BPF_MAX_SUBPROGS`, `MAX_USED_MAPS`, `MAX_USED_BTFS`.
  - Core abstract-state structs: `bpf_reg_state`, `bpf_stack_state`, `bpf_reference_state`, `bpf_func_state`, `bpf_verifier_state`, `bpf_verifier_env`.
  - Register/stack typing: `enum bpf_stack_slot_type`, `enum bpf_iter_state`, ref-state types, spill helpers, range helpers.
  - Instruction metadata: `bpf_jmp_history_entry`, `bpf_insn_aux_data`, `bpf_iarray`.
  - Logging: `bpf_verifier_log`, `bpf_log_attr`, log levels and alignment helpers.
  - CFG/SCC/call-chain helpers: subprog info, SCC visit structures, successor queries, prune/jump/checkpoint marks.
  - Large exported verifier/fixup API surface for CFG analysis, kfunc handling, state copying/pruning, stack liveness, optimization passes, and BTF attach checking.
- Dependencies: core BPF header, BTF, filter stack constants, tnum/cnum arithmetic, plus many verifier/source-private types referenced by forward declaration.
- Integration role:
  - Encodes the verifier’s abstract machine: typed registers, stack slots, references, callback frames, and exploration state.
  - Serves as the contract between verifier core and auxiliary passes/fixups/JIT preparation code.
- Risks:
  - Many fields are ordering-sensitive; comments explicitly warn equality logic depends on layout.
  - State explosion and pruning correctness hinge on subtle metadata (`branches`, `equal_state`, `jmp_history`, SCC tracking).
  - Mixed bitfields/packed semantics in history and aux data make maintenance error-prone.
- Study notes:
  - Start with `bpf_reg_state`, `bpf_func_state`, `bpf_verifier_state`, `bpf_verifier_env`.
  - Then study helper macros for spilled regs/stack masks and the mark/query helpers for instruction aux data.
  - This header is interface plus data model; verification algorithms themselves are elsewhere.
