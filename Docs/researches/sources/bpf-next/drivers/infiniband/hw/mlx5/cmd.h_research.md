# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/cmd.h

Source group: `group-001997-eb755accd2fe`
Grouped report: `Docs/researches/groups/group-001997-eb755accd2fe_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/cmd.h`
Purpose: public internal header for mlx5 IB command wrappers.

- Important symbols: declarations for all command helpers in `cmd.c`.
- Dependencies: includes `mlx5_ib.h`, kernel core headers, and `linux/mlx5/driver.h`.
- Integration role: narrow API boundary between firmware-command helpers and the rest of the mlx5 IB driver.
- Risks: no inline logic here, but signature drift between this header and `cmd.c` would immediately break callers.
- Study notes: useful as an index of which firmware commands the mlx5 IB layer relies on directly.
