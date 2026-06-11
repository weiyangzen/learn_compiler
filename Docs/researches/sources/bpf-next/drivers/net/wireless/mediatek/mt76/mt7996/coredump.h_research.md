# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/coredump.h

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/coredump.h`
Purpose: public data structures and compile-time API surface for MT7996 coredump support.

Important symbols/configuration: packed dump payload structs (`mt7996_coredump`, `mt7996_coredump_mem`), memory region/header descriptions, and `CONFIG_DEV_COREDUMP` stubs.

Dependencies/integration: included by coredump implementation and any caller submitting or initializing dumps.

Risks/study notes: the header cleanly degrades to no-op inline stubs when devcoredump is disabled, so call sites do not need their own `#ifdef`s.
