# Research: sources/bpf-next/drivers/tty/tty_ldisc.c

Source group: `group-003392-35a0c1a9993b`
Grouped report: `Docs/researches/groups/group-003392-35a0c1a9993b_research.md`

## `sources/bpf-next/drivers/tty/tty_ldisc.c`
- Owns line-discipline registration and per-tty ldisc lifecycle: lookup, module pinning, open/close, change, hangup, release, and initial setup.
- Important symbols: global `tty_ldiscs[]` under `tty_ldiscs_lock`, `tty_ldisc_ref()`/`tty_ldisc_ref_wait()`, `tty_set_ldisc()`, `tty_ldisc_setup()`, `tty_ldisc_release()`, `tty_ldisc_hangup()`, `tty_ldisc_reinit()`, `tty_ldisc_autoload`. It is the bridge between tty I/O paths and individual ldisc modules.
- Risks/study notes: there are two lifetimes to track at once, module refs and active ldisc refs guarded by `ldisc_sem`. Error recovery is notable: failed ldisc changes restore the old ldisc, then fall back to `N_TTY`, then `N_NULL`.
