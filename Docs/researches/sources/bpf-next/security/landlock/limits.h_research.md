# Research: sources/bpf-next/security/landlock/limits.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/limits.h`
Purpose: defines Landlock-wide numerical limits and mask derivations from UAPI constants. Important symbols: `LANDLOCK_MAX_NUM_LAYERS`, `LANDLOCK_MAX_NUM_RULES`, `LANDLOCK_MASK_ACCESS_FS`, `LANDLOCK_NUM_ACCESS_FS`, `LANDLOCK_MASK_ACCESS_NET`, `LANDLOCK_NUM_ACCESS_NET`, `LANDLOCK_MASK_SCOPE`, `LANDLOCK_NUM_SCOPE`, and `LANDLOCK_MASK_RESTRICT_SELF`. Dependencies: `uapi/linux/landlock.h`. Integration role: central source for compile-time array sizes, bit widths, and syscall flag validation. Risks/study notes: many structures assume 16 layers specifically; changing it has ripple effects into packed audit deny masks and cred/file blob field widths.
