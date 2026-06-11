# Research: sources/bpf-next/include/linux/sched/jobctl.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/jobctl.h`
Purpose: job-control bit definitions and helpers for `task_struct->jobctl`. It centralizes stop/trap/traced/frozen flag positions and pending-mask logic.
Key symbols: `JOBCTL_*` bit positions/masks, `JOBCTL_TRAP_MASK`, `JOBCTL_PENDING_MASK`, and APIs `task_set_jobctl_pending()`, `task_clear_jobctl_trapping()`, `task_clear_jobctl_pending()`.
Integration / risks / study notes: bit layout is shared with signal/scheduler stop-state logic, so accidental reinterpretation would be dangerous. Consumers should rely on named masks rather than hardcoded bits because stop, ptrace, and freezer states overlap in subtle ways.
