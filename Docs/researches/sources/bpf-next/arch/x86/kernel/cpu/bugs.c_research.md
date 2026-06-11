# Research: sources/bpf-next/arch/x86/kernel/cpu/bugs.c

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/bugs.c`
- Purpose: central x86 speculative-execution mitigation orchestrator. It owns per-vulnerability `select/update/apply` flows, SPEC_CTRL/MSR state, boot-parameter parsing, task `prctl` interfaces, SMT re-evaluation, and sysfs vulnerability reporting.
- Important symbols: `x86_spec_ctrl_base`, per-CPU `x86_spec_ctrl_current`, `x86_ibpb_exit_to_user`, `x86_pred_cmd`, `x86_return_thunk`, and many `DEFINE_STATIC_KEY_*` gates such as `switch_mm_cond_ibpb`, `switch_to_cond_stibp`, `cpu_buf_idle_clear`, and `switch_vcpu_ibpb`.
- Configuration and control surface: most mitigations default from `CONFIG_MITIGATION_*` Kconfig flags and can be overridden by `early_param(...)` handlers like `mds=`, `spectre_v2=`, `retbleed=`, `l1tf=`, `spec_store_bypass_disable=`, `vmscape=`, `tsa=`, and many others.
- Dependencies: heavily tied to CPUID/bug flags from `common.c`, MSR helpers, task/thread flags, SMT state, KVM exports, unprivileged eBPF state, and capability toggles such as `setup_force_cpu_cap()` / `setup_clear_cpu_cap()`.
- Integration role: `cpu_select_mitigations()` is the key entry point called after CPU feature discovery. Ordering matters: `spectre_v2` updates feed `retbleed`, `its`, `spectre_v2_user`, `srso`, and `vmscape`; VERW-based mitigations share `verw_clear_cpu_buf_mitigation_selected`; AP bringup uses `x86_spec_ctrl_setup_ap()`.
- Runtime interfaces: `arch_prctl_spec_ctrl_set/get()` exposes per-task controls for SSB, indirect branch, and L1D flush; `arch_seccomp_spec_mitigate()` force-disables selected modes for seccomp tasks; `cpu_bugs_smt_update()` reprograms mitigation behavior when SMT topology changes.
- Risks: this file is order-sensitive and policy-heavy. A mitigation can silently override another, hardware/ucode presence changes behavior late, and some warning strings explicitly admit “vulnerable” or “ucode needed” fallback states. Per-CPU MSR caching must stay coherent with delayed writes on IBRS-capable systems.
- Study notes: read it as three layers: attack-vector policy (`should_mitigate_vuln()`), vulnerability-specific state machines, then user-visible reporting (`sysfs`/`prctl`). The Spectre v2, Retbleed, SRSO, ITS, and BHI paths form the densest dependency cluster.
