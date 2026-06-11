# Research: sources/bpf-next/arch/riscv/kvm/vcpu_timer.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vcpu_timer.c`
- Purpose and integration: per-vCPU virtual timer backend used by SBI time emulation and timer register access. It supports either host `VSTIMECMP`/SSTC-backed delivery or hrtimer-based emulation.
- Key symbols/config/deps/risks: core paths are `kvm_riscv_delta_cycles2ns()`, hrtimer expiry callbacks, `kvm_riscv_vcpu_timer_{restore,sync,save}`, and `kvm_riscv_vcpu_{get,set}_reg_timer()`. Study the backend-selection logic around `kvm_riscv_isa_check_host(SSTC)` and the `set_reg_timer()` state case: enabling the timer passes `reg_val` to `timer_next_event()` rather than `t->next_cycles`, which is suspicious and worth verifying.
