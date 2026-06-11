# Research: sources/bpf-next/security/Makefile

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/security/Makefile`
- Purpose: build manifest for the security subsystem.
- Important symbols/configuration: unconditional `commoncap.o`; conditional object/subdir inclusion keyed off `CONFIG_SECURITY`, `CONFIG_SECURITYFS`, specific LSM configs, `CONFIG_BPF_LSM`, `CONFIG_INTEGRITY`, etc.
- Dependencies/integration: Kbuild aggregation point connecting `security/` core objects with per-LSM subdirectories.
- Risks/study notes: ordering matters for some linked objects and implied init behavior, though finer LSM runtime order is configured elsewhere.
