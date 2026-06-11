# Research: sources/bpf-next/arch/s390/include/asm/ebcdic.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/ebcdic.h`
Purpose/role: declares conversion tables between ASCII and EBCDIC variants and provides the `codepage_convert()` block-translation helper. Convenience macros like `ASCEBC`, `EBCASC`, `EBC_TOLOWER`, and `EBC_TOUPPER` wrap specific tables.

Dependencies/integration: used anywhere s390 interacts with EBCDIC-formatted hypervisor or device data. Study note: conversion is done with the `tr` instruction in 256-byte chunks and an `exrl` tail, so the buffer is modified in place.
