# Research: sources/bpf-next/fs/hfs/trans.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/trans.c`
- Purpose: translate filenames between HFS Macintosh encoding and VFS-visible names.
- Important symbols: `hfs_mac2asc()` converts disk names to output charset and maps `'/'` to `':'`; `hfs_asc2mac()` performs the inverse and zero-fills the fixed-size HFS name buffer.
- Dependencies/integration: uses optional `nls_disk` and `nls_io` tables from mount options, and is called by catalog key builders and readdir/lookup paths.
- Risks/study notes: conversion is lossy in error cases (`'?'` fallback) and separator mapping is hard-coded. Name length is bounded by fixed HFS limits, so multi-byte NLS conversions can truncate earlier than the VFS name length suggests.
