# Research: sources/bpf-next/arch/arm64/kernel/proton-pack.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/proton-pack.c`
Purpose: Spectre mitigation policy, detection, reporting, task control, and alternative patch hooks for v1/v2/v3a/v4/BHB on arm64. Key symbols: mitigation state globals, `cpu_show_*` sysfs reporters, `spectre_v2/v4/bhb_*` detection/enabling helpers, prctl handlers for SSBD, and patch callbacks like `spectre_v4_patch_fw_mitigation_enable()` / `spectre_bhb_patch_loop_iter()`. Dependencies: SMCCC firmware calls, MIDR safelists, cpufeatures, vector selection, BPF config, and per-CPU hardening data. Integration: connects CPU capability discovery, boot params, per-task speculation policy, and runtime vector/firmware hardening. Risks/study notes: mixed-CPU systems and late CPU onlining are core complexity drivers; state updates are monotonic via `update_mitigation_state()`, and several mitigations deliberately degrade to “vulnerable” when users disable them via cmdline/prctl.
