# Research: sources/bpf-next/kernel/printk/internal.h

Source group: `group-003925-f2082893e5d8`
Grouped report: `Docs/researches/groups/group-003925-f2082893e5d8_research.md`

## `sources/bpf-next/kernel/printk/internal.h`
- Purpose: central internal contract for the printk subsystem. It exposes shared constants, core externs, helper macros, and many compile-time fallback stubs.
- Important configuration-sensitive pieces:
  - `printk_sysctl_init()` / `devkmsg_sysctl_set_loglvl()` exist only with both `CONFIG_PRINTK` and `CONFIG_SYSCTL`.
  - `force_legacy_kthread()` becomes hardwired `true` on `CONFIG_PREEMPT_RT`, shaping runtime flush policy.
  - When `CONFIG_PRINTK=n`, almost every runtime helper becomes a benign inline stub, keeping the rest of the kernel linkable.
- Important symbols/constants:
  - Size limits: `PRINTK_PREFIX_MAX`, `PRINTK_MESSAGE_MAX`, `PRINTKRB_RECORD_MAX`.
  - `enum printk_info_flags`: `LOG_FORCE_CON`, `LOG_NEWLINE`, `LOG_CONT`.
  - Global state externs: `prb`, `printk_kthreads_running`, `printk_kthreads_ready`, `have_boot_console`, `have_nbcon_console`, `have_legacy_console`, `legacy_allow_panic_sync`, `console_irqwork_blocked`.
  - Shared data containers: `struct printk_buffers`, `struct printk_message`, `printk_shared_pbufs`.
- `printk_get_console_flush_type()` is the key policy helper. Given runtime state and `nbcon_get_default_prio()`, it chooses whether current context should flush via nbcon atomic, nbcon offload, legacy direct, or legacy offload.
- Dependencies: console SRCU/flags model, nbcon priority model, ringbuffer message formatting APIs, and RCU wait infrastructure.
- Integration role: both `printk.c` and `nbcon.c` depend on this header for shared semantics. It is the main point where build-time configs are converted into callable runtime interfaces.
- Risk/study note: the header mixes policy and mechanism. `printk_get_console_flush_type()` embeds nontrivial panic/emergency behavior, so changes here can silently alter flush behavior across many call sites.
