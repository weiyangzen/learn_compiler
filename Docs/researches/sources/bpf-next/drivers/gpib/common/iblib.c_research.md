# Research: sources/bpf-next/drivers/gpib/common/iblib.c

Source group: `group-001305-0920acbc0d86`
Grouped report: `Docs/researches/groups/group-001305-0920acbc0d86_research.md`

## `sources/bpf-next/drivers/gpib/common/iblib.c`
- Purpose: protocol/library layer above board-specific drivers, implementing generic IEEE-488 operations in terms of `board->interface` callbacks plus core timers/status handling.
- Important symbols: `ibcac`, `ibcmd`, `ibgts`, `ibrd`, `ibwrt`, `ibrpp`, `ibpad`, `ibsad`, `ibeos`, `ibsic`, `ibrsc`, `ibsre`, `ibwait`, `general_ibstatus`, `ibonline`, `iboffline`.
- Integration role: this is the main adapter between ioctl-level requests and provider capabilities. It normalizes controller state transitions, timeout handling, autopoll thread behavior, address setup, and wait/status semantics across all hardware backends.
- Dependencies: uses `os_start_timer()/os_remove_timer()` from `gpib_os.c`, queue helpers from the common core, and driver callbacks like `take_control`, `line_status`, `serial_poll_response2`, `t1_delay`.
- Concurrency/model: `ibonline()` allocates board buffers, calls `attach()`, and starts an autospoll kernel thread; `iboffline()` stops the thread then detaches. `ibwait()` intentionally drops `big_gpib_mutex` while sleeping and reconstructs status on wake.
- Risks: timer semantics are operation-scoped but some comments already note that looping callers can effectively extend total timeout beyond a single logical transfer; `ibrpp()` returns `-1` instead of a specific errno on `ibcac` failure; autospoll treats `retval <= 0` as “stuck SRQ”, which conflates no-polled-device results with error.
- Study notes: this file is the best place to learn expected provider contract. If a board driver implements the `gpib_interface` correctly, most bus behavior comes from here.
