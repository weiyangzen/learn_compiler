# Research: sources/bpf-next/drivers/tty/sysrq.c

Source group: `group-003391-4ba711d8a632`
Grouped report: `Docs/researches/groups/group-003391-4ba711d8a632_research.md`

## `sources/bpf-next/drivers/tty/sysrq.c`
Purpose: core Magic SysRq implementation. It maps SysRq keys to privileged crash/debug/recovery handlers, exposes runtime enable/disable controls, supports `/proc/sysrq-trigger`, and optionally intercepts keyboard input events to recognize Alt+SysRq and reset sequences.

Important symbols/configuration:
- Global gating: `sysrq_enabled`, `sysrq_always_enabled`, `sysrq_on()`, `sysrq_on_mask()`, `sysrq_mask()`, boot param `sysrq_always_enabled`.
- Operation table: `struct sysrq_key_op`, `sysrq_key_table[62]`, `sysrq_key_table_key2index()`, `register_sysrq_key()` / `unregister_sysrq_key()`.
- Dispatch: `__handle_sysrq()` performs RCU-protected lookup, enable-mask checks, forced console printing, and help output.
- Built-in handlers include loglevel, SAK, unraw, crash, reboot, sync, remount-ro, show locks/registers/state/memory/timers, kill/term, OOM, thaw, RT normalization, replay logs.
- Input path (`CONFIG_INPUT`): `struct sysrq_state`, `sysrq_filter()`, `sysrq_handle_keypress()`, reinjection work, reset-sequence parsing, DT config `/chosen/linux,sysrq-reset-seq`, module params `reset_seq` and `sysrq_downtime_ms`.
- Sysctl/proc integration: `sysrq_sysctl_handler()` under `kernel.sysrq`; `/proc/sysrq-trigger` write handler supports single-command or bulk mode with leading `_`.

Dependencies:
- Scheduler/debug/RCU/reboot/mm/fs subsystems because handlers trigger global actions.
- Input subsystem for live keyboard interception.
- Proc/sysctl frameworks for control surfaces.
- Workqueues/timers for deferred reset/OOM/all-CPU reporting.

Integration role:
- Central registry for in-kernel SysRq consumers.
- Serves both hardware keyboard events and explicit software triggers.
- Uses RCU + spinlock so modules can swap handlers safely while dispatch may be in flight.

Risks:
- Handlers intentionally perform disruptive operations; misuse of enable masks or proc access is high impact.
- Input-state machine is subtle: suppression, reinjection, modifier tracking, and reset-sequence cancellation must stay coherent across repeats/releases.
- `sysrq_handle_crash()` assumes an RCU read lock is held by dispatcher and explicitly unlocks before `panic()`.

Study notes:
- Separate “policy” (`sysrq_enabled`, masks, sysctl) from “mechanism” (`__handle_sysrq`, key table, input filter).
- The reset-sequence path is independent of ordinary SysRq dispatch and can reboot even when the active key combination is not producing a printable SysRq command.
- `__sysrq_swap_key_ops()` plus `synchronize_rcu()` is the key safety pattern for module-registered handlers.
