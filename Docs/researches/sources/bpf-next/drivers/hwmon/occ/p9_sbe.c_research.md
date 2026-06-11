# Research: sources/bpf-next/drivers/hwmon/occ/p9_sbe.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/occ/p9_sbe.c`
- Purpose: POWER9/POWER10 OCC transport driver using SBE FIFO over FSI, with FFDC capture for SBE-side failures.
- Important symbols: `struct p9_sbe_occ` extends `struct occ` with SBE error/FFDC storage; `p9_sbe_occ_send_cmd()` wraps `fsi_occ_submit()`, retries checksum errors, translates OCC return codes, and stores FFDC blobs on transport errors; `bin_attr_ffdc` exposes the saved data as a binary sysfs file.
- Configuration/dependencies: platform driver matched via OF (`ibm,p9-occ-hwmon`, `ibm,p10-occ-hwmon`), requires a parent SBE/FSI device. Sets `powr_sample_time_us = 500` and poll data byte `0x20`.
- Integration role: newer OCC transport frontend that plugs into the same common parser/sysfs layer but adds diagnostic FFDC retrieval for host/SBE failures.
- Risks: FFDC is only preserved for the first outstanding SBE error until read out; retry policy only special-cases `-EBADE`; probe suppresses `-ESHUTDOWN` into `-ENODEV`, which avoids noise but can hide host-state context.
- Study notes: this file’s main added value over the P8 frontend is error handling/diagnostics, not polling semantics.
