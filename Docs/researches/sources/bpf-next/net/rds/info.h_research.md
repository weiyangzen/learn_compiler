# Research: sources/bpf-next/net/rds/info.h

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/info.h`
- Purpose: public interface for the RDS info snapshot subsystem.
- Important symbols: `struct rds_info_lengths`, opaque `struct rds_info_iterator`, callback typedef `rds_info_func`, and exported helper prototypes.
- Dependencies/integration/risks: included by `rds.h` and producers/consumers of info records; important study note is the contract that producers must always set `lens` even when they do not copy payload.
