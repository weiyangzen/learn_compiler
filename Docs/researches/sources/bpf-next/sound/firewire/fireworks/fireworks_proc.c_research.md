# Research: sources/bpf-next/sound/firewire/fireworks/fireworks_proc.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireworks/fireworks_proc.c`
- Purpose: Procfs diagnostics for Fireworks hardware, firmware info, meters, and transaction queue occupancy.
- Important symbols/configuration: Exposes `firewire/clock`, `firmware`, `meters`, and `queues`. `proc_read_phys_meters()` interprets grouped physical input/output meter topology from cached hwinfo and live meter reads.
- Dependencies/integration: Uses command helpers `snd_efw_command_get_hwinfo()`, `get_clock_source()`, `get_sampling_rate()`, and `get_phys_meters()`.
- Risks: In `proc_read_hwinfo()`, the “phys in grp” loop prints `phys_out_grps` fields instead of `phys_in_grps`; that looks like a likely reporting bug in proc output only.
- Study notes: `queues` reflects response ring-buffer occupancy, useful when studying hwdep/raw transaction flow.
