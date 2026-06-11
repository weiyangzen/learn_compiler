# Research: sources/bpf-next/drivers/macintosh/windfarm_pid.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_pid.c`
- Purpose: implements the two fixed-point PID helpers used by the Windfarm control loops.
- Key symbols: `wf_pid_init()/wf_pid_run()` for generic loops, `wf_cpu_pid_init()/wf_cpu_pid_run()` for CPU power+temperature loops. Math uses 64-bit accumulators and right shifts of `36`/`20`.
- Dependencies/integration: consumed broadly by `pm72`, `pm81`, `pm91`, `pm112`, `pm121`, and `rm31`.
- Risks/study notes: there is no internal validation of `history_len`; callers must keep it within the bounds from `windfarm_pid.h`. Tuning assumes fixed-point units chosen by platform firmware/EEPROM data.
