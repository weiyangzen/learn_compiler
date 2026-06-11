# Research: sources/bpf-next/security/landlock/access.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/access.h`
Purpose: centralizes Landlock access-bit types and helpers for filesystem, network, and scope rights. Important symbols: `_LANDLOCK_ACCESS_FS_INITIALLY_DENIED` forces `FS_REFER` into handled masks; `_LANDLOCK_ACCESS_FS_OPTIONAL` marks `FS_TRUNCATE` and `FS_IOCTL_DEV` for special deny-mask compression; `struct access_masks`, `union access_masks_all`, `struct layer_access_masks`, and `deny_masks_t` define the bit layouts used everywhere else. Dependencies: UAPI `linux/landlock.h`, local `limits.h`, and kernel bit/build helpers. Integration role: shared contract for rulesets, auditing, path checks, and per-open-file optional-right tracking. Risks/study notes: heavy reliance on compile-time shape checks and `LANDLOCK_MAX_NUM_LAYERS` being a power of two; any new optional access right or wider layer count requires revisiting deny-mask packing and related assertions.
