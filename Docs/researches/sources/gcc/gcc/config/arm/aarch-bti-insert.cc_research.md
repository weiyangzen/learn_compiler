# Research: sources/gcc/gcc/config/arm/aarch-bti-insert.cc

## Purpose
`aarch-bti-insert.cc` implements a late RTL pass that inserts Branch Target Identification instructions for Arm/AArch64 when `-mbranch-protection=bti` or `-mbranch-protection=standard` is enabled. Its role is to harden indirect control-flow targets.

## Important APIs/data structures
- Defines `pass_data_insert_bti` and the pass class `pass_insert_bti : public rtl_opt_pass`.
- Core helpers are `call_needs_bti_j (rtx_insn *)` and `rest_of_insert_bti ()`.
- Uses target hooks/helpers declared elsewhere: `aarch_bti_enabled`, `aarch_bti_arch_check`, `aarch_gen_bti_c`, `aarch_gen_bti_j`, `aarch_bti_j_insn_p`, `aarch_pac_insn_p`, and `aarch_fun_is_indirect_return`.
- Traverses CFG and RTL via `FOR_EACH_BB_FN`, `BB_HEAD`, `BB_END`, `LABEL_P`, `JUMP_P`, `tablejump_p`, `CALL_P`, and `cgraph_node::get`.

## Control flow
- `gate` enables the pass only when BTI is requested, and performs an architecture check first.
- `rest_of_insert_bti` iterates every basic block and every instruction.
- Label targets that are preserved or marked as non-local-goto targets get a `BTI J`.
- Jump-table labels discovered through `tablejump_p` are scanned and protected with `BTI J` unless one is already present.
- Calls that may return indirectly, such as `setjmp` or functions marked for indirect return, get a trailing `BTI J`.
- After CFG traversal, the pass inserts a `BTI C` at function entry unless the function is only called directly or already begins with PAC protection.

## Dependencies
- Depends on GCC RTL, CFG, cgraph, and pass infrastructure headers.
- Depends on Arm shared helpers from the Arm/AArch common backend for BTI/PAC detection and instruction generation.
- Assumes earlier transformations already restricted indirect tail calls to x16/x17, which is why the pass never needs `BTI JC`.

## Integration points
- Runs as a machine-dependent RTL pass before branch shortening.
- Connects branch-protection option parsing to actual emitted instructions.
- Uses cgraph call information to decide whether a function entry really needs protection.

## Risks
- The pass must avoid duplicate BTI insertion, especially around jump tables and preserved labels.
- It reasons over late RTL structure; if earlier passes introduce new indirect targets after this pass, coverage would be incomplete.
- Security behavior depends on target helper correctness, especially indirect-return classification and PAC detection.

## Test/build signals
- Build signals include successful registration of the pass and resolution of all AArch helpers.
- Runtime and assembly tests should confirm BTI insertion at function entries, jump-table targets, non-local goto labels, and indirect-return call sites, while avoiding insertion for directly-called-only functions and PAC-protected entries.
