# Research: sources/bpf-next/kernel/printk/printk.c

Source group: `group-003925-f2082893e5d8`
Grouped report: `Docs/researches/groups/group-003925-f2082893e5d8_research.md`

## `sources/bpf-next/kernel/printk/printk.c`
- Purpose: primary printk subsystem implementation. It owns the global ringbuffer, `/dev/kmsg`, syslog/syscall interfaces, console registration and flushing, boot parameter parsing, threaded/deferred output, and panic/suspend interactions.
- Global architecture visible here:
  - `prb` is the active ringbuffer backend, initially static and optionally migrated to a larger dynamic ringbuffer by `setup_log_buf()`.
  - Console state is split between `console_mutex` for list/flag updates, `console_sem` for legacy printing serialization, and `console_srcu` for lockless console iteration.
  - Runtime console categories are tracked by `have_legacy_console`, `have_nbcon_console`, and `have_boot_console`.
- Message ingestion:
  - `vprintk_store()` formats and stores records into the ringbuffer, strips inline log prefixes, tracks recursion per CPU/NMI context, stamps timestamps/caller metadata, and supports `LOG_CONT` continuation into the previous record.
  - `vprintk_emit()` is the higher-level entry point that suppresses output in panic/filtered cases, computes flush policy via `printk_get_console_flush_type()`, stores the message, then triggers atomic flush, printer-thread wakeup, direct legacy printing, or deferred output as appropriate.
- Userspace interfaces:
  - `/dev/kmsg` support is implemented by `devkmsg_open/read/write/poll/llseek/release`, with ratelimiting and optional userspace-injected facility/level parsing.
  - `do_syslog()` and `syslog_print*()` expose traditional syslog actions, including unread-size tracking, clear semantics via `clear_seq`, and console loglevel control.
  - `log_buf_vmcoreinfo_setup()` exports ringbuffer symbols/layout offsets to vmcore consumers.
- Message formatting/export helpers:
  - `printk_parse_prefix()`, `record_print_text()`, extended header/body printers, and `printk_get_next_message()` convert ringbuffer records into legacy or structured output.
  - `console_prepend_dropped()` and `console_prepend_replay()` annotate console output when state demands it.
- Console selection/registration pipeline:
  - Early parsing uses `console_setup()`, `__add_preferred_console()`, `match_devname_and_update_preferred_console()`, and braille hooks.
  - `register_console()` decides enablement, allocates nbcon state when needed, computes initial sequence, inserts into the console list, emits “enabled”, optionally unregisters boot consoles, and reevaluates printer-thread setup.
  - `unregister_console_locked()` disables flushing, removes from SRCU list safely, updates global console-type flags, frees nbcon resources, and emits “disabled”.
- Flush and synchronization paths:
  - Legacy printing revolves around `console_lock()` / `console_unlock()` and `console_flush_all()`.
  - Busy handoff for legacy printers is implemented by `console_lock_spinning_enable()`, `console_lock_spinning_disable_and_check()`, and `console_trylock_spinning()`.
  - `pr_flush()` waits until usable consoles catch up to a target reserved sequence.
  - Deferred output uses per-CPU irq_work and `wake_up_klogd()` / `defer_console_output()`.
- Threading/lifecycle:
  - A legacy printer kthread may exist on PREEMPT_RT or when forced; nbcon printer lifecycle is coordinated from this file via `printk_kthreads_check_locked()` and shutdown syscore hooks.
  - Suspend/resume paths block irq_work, mark consoles suspended/enabled via SRCU-visible flags, and trigger resume flushing.
- Panic/emergency support:
  - `printk_legacy_allow_panic_sync()`, `console_flush_on_panic()`, `console_try_replay_all()`, and SMP printk CPU sync helpers support controlled panic-time output.
  - `debug_non_panic_cpus` can relax panic CPU suppression.
- Configuration knobs and boot params visible here include `printk.devkmsg=`, `log_buf_len=`, `ignore_loglevel`, `boot_delay`, `console_msg_format=`, `console=`, `no_console_suspend`, `console_suspend`, `console_no_auto_verbose`, `keep_bootcon`, and `always_kmsg_dump`.
- Risks/study notes:
  - This file mixes early boot code, fast paths, user ABI, and complex console concurrency; regressions can affect both functionality and observability.
  - Several invariants depend on exact lock ordering between `console_mutex`, `console_sem`, and `console_srcu`.
  - Ringbuffer migration in `setup_log_buf()` is race-conscious but delicate: it copies once under IRQ disable, then replays the tail again to catch late early-buffer records.
  - The file is also ABI-relevant: `/dev/kmsg` formatting, `syslog(2)` behavior, vmcoreinfo exports, and console boot-parameter parsing are all externally consumed behaviors.
