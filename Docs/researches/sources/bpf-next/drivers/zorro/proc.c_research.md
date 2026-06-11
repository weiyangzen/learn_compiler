# Research: sources/bpf-next/drivers/zorro/proc.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/zorro/proc.c`
- Purpose: procfs interface for Zorro bus enumeration and per-slot raw `ConfigDev` exposure under `/proc/bus/zorro`.
- Dependencies/integration: depends on global Zorro arrays (`zorro_autocon`, `zorro_num_autocon`) and is only installed on Amiga systems with Zorro hardware. Risks/study notes: the binary per-device read path synthesizes a big-endian `ConfigDev`; proc entry size is set to `sizeof(struct zorro_dev)` even though readback returns `struct ConfigDev`, which is worth verifying against proc consumers.
