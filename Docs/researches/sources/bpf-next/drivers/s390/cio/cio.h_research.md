# Research: sources/bpf-next/drivers/s390/cio/cio.h

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/cio.h`
Purpose: core CIO type definitions and public prototypes.

- Important symbols: hardware-facing `struct pmcw`, `struct schib`, desired-state `struct schib_config`, and runtime `struct subchannel`; `enum sch_todo` defines slow-path priorities.
- API surface: subchannel enable/disable/start/cancel/clear/resume/halt, TM helpers, SCHIB refresh/commit, console helpers, and exported `cio_irb`.
- Dependencies: architecture CIO/FCX/TPI headers and local `chsc.h`.
- Integration role: common header tying CSS, device FSM, and low-level I/O helpers together.
- Risks: packed bitfields mirror hardware layout; incorrect assumptions about endianness or alignment would be dangerous.
- Study notes: `subchannel` carries both hardware snapshot (`schib`) and kernel orchestration state (`driver`, `todo_work`, `config`, `ssd_info`).
