# Research: sources/bpf-next/arch/riscv/kernel/ptrace.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/ptrace.c`
Implements RISC-V ptrace regset support for general registers, floating-point state, vector state, tagged-address control, and user CFI state. It also exposes register-offset lookup helpers and kernel-stack inspection helpers.

Key regset handlers are `riscv_gpr_get/set`, `riscv_fpr_get/set`, `riscv_vr_get/set/active`, `tagged_addr_ctrl_get/set`, and `riscv_cfi_get/set`, all assembled into `riscv_user_regset[]`. Vector handling is the most complex: it validates `vtype`, `vl`, `vcsr`, and `vlenb` in `invalid_ptrace_v_csr()` before accepting register writes, and only exposes the regset when vector state is active. `update_regset_vector_info()` patches the vector regset element count after runtime VLEN sizing.

Compat support is limited to GPR/FPR regsets via `compat_riscv_user_regset[]`. Integration role is with generic ptrace/core dump infrastructure through `task_user_regset_view()`. Risks are ABI exactness and partial-copy semantics; user regset code must preserve layout and reject reserved/invalid vector encodings to avoid corrupting task state.
