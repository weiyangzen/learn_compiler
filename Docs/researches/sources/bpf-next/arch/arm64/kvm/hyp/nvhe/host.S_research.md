# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/host.S

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/host.S`
- Purpose: low-level EL2 host entry/exit path, host exception vectors, panic path, and raw SMC forwarding glue.
- Important symbols/config: `__host_exit` saves host GPRs and calls `handle_trap`; `__host_enter` restores and `eret`s; `__hyp_do_panic` prepares return to host panic handler; `__kvm_hyp_host_vector` defines host EL2 vectors; `__kvm_hyp_host_forward_smc` marshals `x0`-`x17` through `smc #0`. Pointer-auth save/restore is conditional on `CONFIG_ARM64_PTR_AUTH_KERNEL` and `ARM64_KVM_PROTECTED_MODE`.
- Dependencies/integration: uses `kvm_cpu_context` layout macros, ptrauth helpers, host vector symbol from init, and the C trap handler in `hyp-main.c`.
- Risks/study notes: register preservation is ABI-critical; vector slots must stay within 0x80 bytes; panic behavior depends on whether host context was fully saved. Read with `switch.c` and `hyp-main.c` to follow trap-to-return control flow.
