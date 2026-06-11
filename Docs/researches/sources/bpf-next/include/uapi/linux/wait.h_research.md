# Research: sources/bpf-next/include/uapi/linux/wait.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/wait.h`
Purpose: exported wait/waitid flag and selector constants. Important symbols are `WNOHANG`, `WEXITED`, `WNOWAIT`, clone/thread/all modifiers, and `P_ALL/P_PID/P_PGID/P_PIDFD`. No structs or dependencies beyond the include guard; integration role is libc/kernel agreement on wait option bit values. Risk/study note: pure ABI constants, so any renumbering would be catastrophic.
