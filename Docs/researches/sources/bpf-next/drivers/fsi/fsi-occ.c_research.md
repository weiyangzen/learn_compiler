# Research: sources/bpf-next/drivers/fsi/fsi-occ.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-occ.c`
- Purpose: OCC userspace and in-kernel access layer built on top of SBEFIFO, sending OCC SRAM commands and exposing a miscdevice plus optional hwmon child device.
- Important symbols: `struct occ`, per-open `struct occ_client`, and response parsing via `struct occ_response`. Core flow is `fsi_occ_submit()` -> `occ_putsram()` -> `occ_trigger_attn()` -> poll `occ_getsram()` until matching sequence/cmd -> checksum verify.
- Dependencies/integration: depends on SBEFIFO command helpers (`sbefifo_submit`, `sbefifo_parse_status`), miscdevice API, optional OF child `occ-hwmon`, and exported `fsi_occ_submit()` for kernel users.
- Risks: command/response framing includes internal sequence-number rewriting and checksum management, so callers must use this API rather than trying to speak raw SRAM protocol. Timeout handling is polling-based and response-matching is strict on sequence and command type.
- Study notes: this file is effectively a protocol adapter from OCC SRAM mailboxes to Linux device APIs. The P9 vs P10 split is mostly in SRAM addresses and command framing.
