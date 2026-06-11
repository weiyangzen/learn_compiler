# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/psci-relay.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/psci-relay.c`
- Purpose: intercepts host PSCI SMC calls, forwards safe ones to firmware, and rewrites CPU_ON/SUSPEND flows so resumed CPUs re-enter EL2/hyp before returning to the host.
- Important symbols/config: `kvm_host_psci_config` carries host-advertised PSCI version and IDs; per-CPU `cpu_on_args`/`suspend_args` store boot targets; `psci_cpu_on()`, `psci_cpu_suspend()`, `psci_system_suspend()` program entry through `kvm_hyp_cpu_entry`/`kvm_hyp_cpu_resume`; `kvm_host_psci_handler()` is the trap hook.
- Dependencies/integration: uses `cpu_logical_map()` from `hyp-smp.c`, percpu init params, SMCCC wrappers, and host re-entry assembly `__host_enter`.
- Risks/study notes: only CPUs online at KVM init can be booted; lockless suspend args rely on self-suspend semantics; PSCI ABI handling varies across 0.1/0.2/1.x and is partly data-driven from `kvm_host_psci_config`.
