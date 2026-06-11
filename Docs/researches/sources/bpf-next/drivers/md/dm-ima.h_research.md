# Research: sources/bpf-next/drivers/md/dm-ima.h

Source group: `group-002078-d6086241b91a`
Grouped report: `Docs/researches/groups/group-002078-d6086241b91a_research.md`

## `sources/bpf-next/drivers/md/dm-ima.h`
Purpose: compile-time interface and state structures for DM IMA support. Important symbols/config: buffer-length macros, `DM_IMA_VERSION_STR`, `struct dm_ima_device_table_metadata`, and `struct dm_ima_measurements`; under `CONFIG_IMA` it declares the measurement hooks, otherwise provides no-op inline stubs. Dependencies: DM version macros and `struct mapped_device`/`struct dm_table` from DM core. Integration role: this header makes IMA support optional without cluttering callers; it also defines the cached metadata/hash state that `dm-ima.c` populates across device lifecycle events. Risks: fixed buffer constants shape the serialization strategy in `dm-ima.c`; consumers should not assume hooks do anything when `CONFIG_IMA` is off. Study notes: small header, but it explains the active/inactive-table cache model used throughout the implementation.
