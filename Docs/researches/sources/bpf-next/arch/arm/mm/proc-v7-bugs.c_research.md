# Research: sources/bpf-next/arch/arm/mm/proc-v7-bugs.c

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-v7-bugs.c`
- Purpose: Runtime Spectre v2 / BHB mitigation selection and installation for ARMv7-class CPUs.
- Key symbols/config: `spectre_v2_get_cpu_fw_mitigation_state()`, per-CPU `harden_branch_predictor_fn`, `spectre_v2_install_workaround()`, `cpu_v7_spectre_v2_init()`, `cpu_v7_spectre_bhb_init()`, `cpu_v7_ca8_ibe()`, `cpu_v7_ca15_ibe()`, `cpu_v7_bugs_init()`.
- Dependencies/integration: Talks to firmware via SMCCC (`SMC`/`HVC`), may replace `cpu_do_switch_mm` with workaround-aware variants, and updates global Spectre state through `spectre_v2_update_state()`.
- Risks/study notes: Mitigation method depends on CPU part, firmware conduit, and optional AUXCR IBE bits; mixed-CPU systems can disagree on BHB method and mark the system vulnerable. This file is policy/orchestration, not low-level cache code, but it directly alters MM switch behavior under hardening configs.
