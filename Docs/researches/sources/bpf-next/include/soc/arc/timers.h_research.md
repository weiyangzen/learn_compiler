# Research: sources/bpf-next/include/soc/arc/timers.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/arc/timers.h`
Declares ARC timer auxiliary register numbers, control bits, `ARC_TIMERN_MAX`, and the timer BCR layout `struct bcr_timer`. It depends on `arc_aux.h` for low-level access.

Integration role is a minimal register-definition header for ARC timer/RTC probing and programming. Risks are bitfield layout portability and the fact that this header exposes only raw register constants, so correctness depends on users applying the right aux access and masking. Study note: the BCR tells whether timer0/timer1/RTC/RTSC exist, which likely gates feature probing elsewhere.
