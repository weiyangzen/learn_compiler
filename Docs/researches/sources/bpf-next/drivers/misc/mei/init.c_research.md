# Research: sources/bpf-next/drivers/misc/mei/init.c

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/init.c`
Purpose: MEI core lifecycle management: state-string helpers, firmware status formatting, reset/start/restart/stop flows, and base device initialization.

Important symbols/configuration:
- `mei_reset()`, `mei_start()`, `mei_restart()`, `mei_stop()` are the main lifecycle entry points.
- `mei_device_init()` initializes locks, queues, work items, wait queues, default timeouts, client maps, and runtime flags.
- `mei_cancel_work()` stops reset/bus/timer workers.
- `mei_fw_status2str()` formats FW status arrays.

Dependencies:
- Invokes hardware backend ops through wrappers like `mei_hw_reset()`/`mei_hw_start()`.
- Uses HBM helpers for protocol reset/start.
- Tied to work and wait logic from `interrupt.c` and broader `mei_dev.h`.

Integration role:
- Connects transport reset/start to higher-level protocol bring-up and overall device state machine.

Risks:
- `mei_reset()` intentionally continues software cleanup even if hardware reset fails; callers must handle partially reset state.
- Consecutive reset limit disables the device after repeated failures.
- Many paths drop and reacquire the device lock indirectly through lower-level waits.

Study notes:
- `mei_device_init()` is the place to learn default timeout policy and initial queue topology.
- `mei_start()` loops `mei_reset()` until it returns success, then waits for HBM start completion.
