# Research: sources/bpf-next/fs/nls/mac-centeuro.c

Source group: `group-003625-88b430ffa21e`
Grouped report: `Docs/researches/groups/group-003625-88b430ffa21e_research.md`

## `sources/bpf-next/fs/nls/mac-centeuro.c`
- Purpose: generated NLS module for the `maccenteuro` Macintosh Central European charset.
- Important symbols/configuration: same module skeleton as other Mac NLS backends, with `charset2uni`, page-based `page_uni2charset`, `uni2char()`, `char2uni()`, and `table.charset = "maccenteuro"`.
- Dependencies: NLS core registration API and module init/exit macros.
- Integration role: built by `CONFIG_NLS_MAC_CENTEURO`; provides conversion coverage for Central European accented Latin characters encoded in the Mac variant.
- Risks: conversion is exact-only and fails hard on missing mappings; case tables are placeholder-filled and do not encode visible per-byte folding here.
- Study notes: this file is structurally identical to sibling `mac-*` modules, so differences are almost entirely in the static mapping tables.
