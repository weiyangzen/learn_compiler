# Research: sources/elfutils/backends/s390_unwind.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/s390_unwind.c`
Purpose: special fallback unwinder for s390 signal trampolines when CFI is absent. Important symbols: `s390_unwind`, instruction sniffing for `svc sigreturn/rt_sigreturn`, stack-frame layout parsing, restoration of PC/GPRs/FPRs, and `*signal_framep = true`. Integration role: highly specialized recovery path for signal frames, not ordinary frame-pointer chasing. Risk is kernel-layout sensitivity and explicit lack of support for “new-style RT frame”.
