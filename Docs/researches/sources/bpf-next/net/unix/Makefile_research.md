# Research: sources/bpf-next/net/unix/Makefile

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/unix/Makefile`
- Purpose: object composition for the AF_UNIX subsystem.
- Important symbols/config: `unix-y := af_unix.o garbage.o`; optional additions `sysctl_net_unix.o` under `CONFIG_SYSCTL`, `unix_bpf.o` under `CONFIG_BPF_SYSCALL`; `unix_diag.o` built from `diag.o` under `CONFIG_UNIX_DIAG`.
- Dependencies: directly mirrors `Kconfig` options.
- Integration role: shows the subsystem split between core socket logic, SCM-rights GC, sysctl, BPF integration, and diagnostics.
- Risks: none at runtime; useful for identifying translation-unit boundaries.
- Study notes: treat it as the map of which files form the core AF_UNIX module versus optional add-ons.
