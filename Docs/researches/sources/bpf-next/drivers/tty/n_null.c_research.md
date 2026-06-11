# Research: sources/bpf-next/drivers/tty/n_null.c

Source group: `group-003375-e9bd835b757b`
Grouped report: `Docs/researches/groups/group-003375-e9bd835b757b_research.md`

## `sources/bpf-next/drivers/tty/n_null.c`
Minimal fallback line discipline `N_NULL`. It exists so the tty layer has a “do nothing / unsupported” discipline for failure paths.

Important symbols and configuration:
- Only two operations are implemented: `n_null_read()` and `n_null_write()`, both returning `-EOPNOTSUPP`.
- `null_ldisc` registers as `.num = N_NULL`, `.name = "n_null"`.

Dependencies and integration role:
- Depends only on basic tty/module infrastructure.
- No open/close/poll/ioctl/receive path is supplied; it is intentionally inert.

Risks and study notes:
- `n_null_init()` uses `BUG_ON(tty_register_ldisc(&null_ldisc))`, so registration failure is treated as fatal rather than recoverable.
- This file is mostly useful as a control/baseline when comparing richer line disciplines.
