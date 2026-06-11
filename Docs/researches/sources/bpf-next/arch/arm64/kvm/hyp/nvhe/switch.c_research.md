# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/switch.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/switch.c`
- Purpose: main guest world-switch implementation for nVHE, including trap activation/deactivation, VGIC/timer/debug/PMU context switching, exit fixup, and panic handling.
- Important symbols/config: percpu `kvm_host_data`, `kvm_hyp_ctxt`, `kvm_hyp_vector`; `__kvm_vcpu_run()` is the core run loop; `__activate_traps()`/`__deactivate_traps()` program EL2 state; `hyp_exit_handlers[]` and `pvm_exit_handlers[]` define guest-exit policy; `hyp_panic()` unwinds to host panic.
- Dependencies/integration: coordinates with `host.S`, `sysreg-sr.c`, `timer-sr.c`, `tlb.c`, `pkvm.c`, sysreg handlers, VGIC/debug/fpsimd code, and tracing.
- Risks/study notes: exit handling differs for protected guests; speculative-AT workarounds require carefully ordered `TCR`/`SCTLR` programming; PMR masking, timer trapping, and debug buffer save/restore all have strict ordering constraints around guest entry/exit.
