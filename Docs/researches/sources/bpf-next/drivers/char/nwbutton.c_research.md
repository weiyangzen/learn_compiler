# Research: sources/bpf-next/drivers/char/nwbutton.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/nwbutton.c`
- Purpose: NetWinder front-panel button driver exposing press sequences through `/dev/nwbutton` and optional in-kernel callbacks/reboot action.
- Important symbols: global `button_press_count`, `button_timer`, wait queue, `button_callback_list`; `button_add_callback()`/`button_del_callback()` manage callback slots; IRQ `button_handler()` counts presses and rearms the sequence timer; `button_sequence_finished()` emits result and optionally calls `kill_cad_pid(SIGINT, 1)`.
- Dependencies/configuration: gated by `machine_is_netwinder()`, uses `IRQ_NETWINDER_BUTTON`; reboot behavior only if `CONFIG_NWBUTTON_REBOOT`.
- Integration role: combines IRQ input, timer-based sequence delimiting, callback dispatch, and a misc-device read interface for user space.
- Risks/study notes: the file itself calls out missing locking; callback list, counts, and read buffer are unsynchronized across IRQ/timer/readers; `button_read()` sleeps unconditionally after `prepare_to_wait()` and ignores `count`/`ppos`, so semantics are very legacy.
