# Research: sources/bpf-next/include/uapi/asm-generic/signal-defs.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/signal-defs.h`
Purpose: generic signal action flag definitions and userspace-visible handler typedefs shared by arch signal headers.

- Important symbols/config: `SA_NOCLDSTOP`, `SA_NOCLDWAIT`, `SA_SIGINFO`, `SA_UNSUPPORTED`, `SA_EXPOSE_TAGBITS`, `SA_ONSTACK`, `SA_RESTART`, `SA_NODEFER`, `SA_RESETHAND`; aliases `SA_NOMASK`, `SA_ONESHOT`; mask ops `SIG_BLOCK`, `SIG_UNBLOCK`, `SIG_SETMASK`; handler types `__sighandler_t`, `__sigrestore_t`; sentinel handlers `SIG_DFL`, `SIG_IGN`, `SIG_ERR`.
- Dependencies: `linux/compiler.h` for `__user` and `__force`.
- Integration role: consumed by `asm-generic/signal.h` and arch headers to define `struct sigaction` behavior and signal-mask APIs.
- Risks: many values are conditionally defined to allow arch overrides; consumers must not assume unused bit ranges are free because comments reserve several for architecture-specific meaning.
- Study notes: `SA_UNSUPPORTED` exists as a probing aid for old-kernel behavior, not a usable runtime feature.
