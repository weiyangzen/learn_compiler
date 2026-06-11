# Research: sources/bpf-next/include/linux/highuid.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/highuid.h`
- Purpose: UID/GID conversion helpers for legacy 16-bit interfaces and filesystems that store 16-bit IDs.
- Important symbols: overflow globals (`overflowuid/gid`, `fs_overflowuid/gid`), defaults, `high2low*`/`low2high*` macros under `CONFIG_UID16`, `SET_UID/GID`, filesystem-specific `fs_high2lowuid/gid`, and split helpers `low_16_bits`/`high_16_bits`.
- Dependencies/integration: type-only header used by syscalls/filesystems that must bridge kernel `uid_t/gid_t` and narrower on-disk or old-ABI forms.
- Risks: conversion is macro-based and size-sensitive; silent overflow collapses to configurable overflow IDs rather than failing. Behavior changes materially with `CONFIG_UID16`.
- Study notes: separate “old syscall ABI compatibility” from “filesystem 16-bit storage” logic; both use overflow sentinels but for different consumers.
