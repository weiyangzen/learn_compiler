# Research: sources/bpf-next/drivers/md/dm-vdo/message-stats.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/message-stats.h`
- Purpose: small public interface for config/stats text rendering.
- Important symbols/config:
  - `vdo_write_config`
  - `vdo_write_stats`
- Dependencies/integration:
  - Depends only on core `types.h`.
- Risks:
  - Buffer ownership/size discipline is entirely caller-managed.
- Study notes:
  - `vdo_write_config()` advances caller-owned `char **buf`, unlike `vdo_write_stats()` which takes a fixed `char *buf`.
