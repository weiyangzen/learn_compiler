# Research: sources/bpf-next/scripts/extract_xc3028.pl

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/extract_xc3028.pl`
- Purpose: firmware extraction/repack script that slices vendor Windows driver binaries into Linux firmware blobs for xc3028/xc2028 tuners.
- Important symbols/configuration: verifies source files with hardcoded MD5s; low-level helpers `get_hunk()`, `write_le16/32/64()`, `write_hunk_fix_endian()`; two large builders `main_firmware_24()` and `main_firmware_27()` emit descriptor tables and payload hunks at hardcoded offsets.
- Dependencies: Perl I/O, `md5sum` command, and specific upstream driver files (`UDXTTM6000.sys`, `hcw85bda.sys`).
- Integration role: conversion tooling from proprietary distribution format to kernel firmware format, not part of runtime kernel behavior.
- Risks and study notes: almost entirely table-driven with magic offsets/sizes, so any source driver variation breaks extraction; `use strict` is commented out; endian-fix logic walks length-prefixed records and assumes the vendor blob layout exactly matches expectations.
