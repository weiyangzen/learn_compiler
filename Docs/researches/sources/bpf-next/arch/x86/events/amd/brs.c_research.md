# Research: sources/bpf-next/arch/x86/events/amd/brs.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/events/amd/brs.c`
- Purpose and key symbols: AMD Zen3 Branch Sampling (BRS) support; key pieces are feature detection `amd_brs_detect/init`, event validation `amd_brs_hw_config`, control paths `amd_brs_enable/disable`, sample extraction `amd_brs_drain`, context-switch poisoning, and low-power callback wiring.
- Dependencies, integration, risks, study notes: plugs into the generic x86 PMU via `x86_pmu.lbr_nr`, static calls, per-CPU `cpu_hw_events`, MSRs `MSR_AMD_DBG_EXTN_CFG` and `MSR_AMD_SAMP_BR_*`; important risks are weak period correlation, saturation semantics, lack of branch-type filtering, and contamination across tasks unless the buffer is poisoned.
