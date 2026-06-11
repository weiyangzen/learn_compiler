# Research: sources/bpf-next/drivers/gpib/common/gpib_os.c

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/common/gpib_os.c`
- Purpose: core Linux-side GPIB support layer: character device registration, per-board global state, ioctl dispatch, descriptor tracking, event/status queues, pseudo-IRQ timers, and driver registration.
- Important symbols: `board_array[]` is the global board table; `ib_fops` exposes `.open/.release/.unlocked_ioctl`; `gpib_register_driver()` and `gpib_unregister_driver()` manage `registered_drivers`; `gpib_request_pseudo_irq()` provides timer-driven polling IRQ emulation.
- IOCTL integration: `ibioctl()` is the main policy gate. It serializes on `board->big_gpib_mutex`, special-cases config/offline ioctls, enforces provider module pinning, checks `board->online`, then gates operational ioctls by `locking_pid` for explicit board mutex ownership.
- Data structures: per-file `gpib_file_private` holds descriptor slots and module-ref state; per-open device addresses are reference-counted in `board->device_list` via `gpib_status_queue`; event and status-byte FIFOs are linked-list based with bounded depth and drop markers (`dropped_byte`, `dropped_event`).
- Dependencies: heavy use of helpers declared in `ibsys.h` and implemented in `iblib.c` (`ibrd`, `ibwrt`, `ibcmd`, `ibwait`, `ibonline`, `iboffline`, etc.); also depends on provider callbacks in `board->interface`.
- Risks: many attach/open/close paths assume external discipline. Notable visible sharp edges are mixed lifetime/locking between descriptor table access and long-running I/O, global mutable `board->use_count`, and error unwinds that do not always undo earlier allocations immediately. `open_dev_ioctl()` increments board device reference counts even when `is_board` is set, which may merit checking against intended semantics.
- Study notes: this file defines the repository’s real ABI surface: ioctl structs and status behavior matter more than per-driver internals for userspace compatibility.
