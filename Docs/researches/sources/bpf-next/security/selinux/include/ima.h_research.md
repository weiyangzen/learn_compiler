# Research: sources/bpf-next/security/selinux/include/ima.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/ima.h`
- Purpose: declaration wrapper for SELinux-to-IMA measurement helpers.
- Important symbols: `selinux_ima_measure_state()`, `selinux_ima_measure_state_locked()`.
- Dependencies: `security.h`; behavior gated by `CONFIG_IMA`.
- Integration role: exposes measurement hooks while compiling to no-ops when IMA is absent.
- Risks: no-op stubs mean callers can invoke unconditionally without feature checks, but measurement coverage disappears under config-off builds.
- Study notes: simple Kconfig facade; real behavior is all in `ima.c`.
