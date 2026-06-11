# Research: sources/bpf-next/net/unix/Kconfig

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/unix/Kconfig`
- Purpose: build-time feature switches for AF_UNIX sockets and optional extras.
- Important symbols/config: `CONFIG_UNIX` enables the subsystem; `CONFIG_AF_UNIX_OOB` enables MSG_OOB support; `CONFIG_UNIX_DIAG` enables the monitoring interface used by `ss`.
- Dependencies: `AF_UNIX_OOB` and `UNIX_DIAG` both depend on `UNIX`.
- Integration role: gates compilation of the `net/unix` codepaths and optional diagnostic features.
- Risks: enabling/disabling `AF_UNIX_OOB` changes protocol behavior and conditionally compiled code in `af_unix.c`.
- Study notes: this file defines the feature matrix that explains many `#ifdef` branches in the AF_UNIX sources.
