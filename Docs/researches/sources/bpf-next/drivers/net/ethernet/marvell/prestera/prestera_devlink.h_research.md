# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_devlink.h

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_devlink.h`
- Purpose: public interface for Prestera devlink integration.
- Important symbols: alloc/free/register/unregister helpers for switch lifetime, per-port devlink registration, trap report/register/unregister entry points.
- Dependencies: includes `prestera.h`, so callers are expected to work with core `struct prestera_switch` / `struct prestera_port`.
- Integration role: this header is the boundary used by `prestera_main.c` and likely RX/TX code to tie devlink into overall switch lifecycle.
- Risks: no visibility into `trap_data` internals here, so lifetime rules are implicit; misuse would be easy if call order diverges from `prestera_main.c`.
- Study notes: very small API surface; behavior is defined almost entirely by `prestera_devlink.c`.
