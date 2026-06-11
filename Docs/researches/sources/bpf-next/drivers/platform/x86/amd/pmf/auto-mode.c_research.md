# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/auto-mode.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/auto-mode.c`
- Purpose: Auto Mode policy engine that transitions between Quiet/Balanced/Performance profiles based on moving-average socket power and BIOS-provided thresholds.
- Key symbols/config: global `config_store`; `amd_pmf_load_defaults_auto_mode()` fills transition constants, power floors, STT/SPL/SPPT/FPPT limits, and fan IDs from `struct apmf_auto_mode`; `amd_pmf_trans_automode()` advances timers and applies the highest-priority satisfied transition.
- Dependencies/integration: consumes periodic metrics collected by PMF core, writes limits through `amd_pmf_send_cmd()`, and optionally updates BIOS fan index through `apmf_update_fan_idx()`.
- Risks/study notes: configuration is global/static, so behavior is singleton-style; transition ordering encodes priority; `AUTO_PERFORMANCE_ON_LAP` is a special mode toggled later by `amd_pmf_update_2_cql()` rather than a fully independent threshold set.
