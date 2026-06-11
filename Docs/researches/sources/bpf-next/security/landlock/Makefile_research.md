# Research: sources/bpf-next/security/landlock/Makefile

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/landlock/Makefile`
- Purpose: build composition for the Landlock LSM.
- Important symbols/config: `obj-$(CONFIG_SECURITY_LANDLOCK) := landlock.o`; core objects include `setup.o`, `syscalls.o`, `object.o`, `ruleset.o`, `cred.o`, `task.o`, `fs.o`, `tsync.o`; optional `net.o` with `CONFIG_INET`; audit objects with `CONFIG_AUDIT`.
- Dependencies: build composition tracks optional networking and audit integrations.
- Integration role: defines the module/object layout of Landlock and highlights which subsystems are conditionally compiled into it.
- Risks: object-level conditionality means behavior and ABI support may vary substantially across configs, especially networking and audit visibility.
- Study notes: this file is the quickest map of Landlock’s implementation split even without the source bodies.
