# Research: sources/bpf-next/drivers/thunderbolt/debugfs.c

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thunderbolt/debugfs.c`
- Purpose: debugfs surface for Thunderbolt/USB4 routers, ports, paths, counters, sideband registers, retimers, services, and optional USB4 lane margining controls/results.
- Important symbols: generic file-op macros `DEBUGFS_ATTR_*`; register dump/write helpers for switch/port/path/counter spaces; sideband register descriptors `port_sb_regs[]` and `retimer_sb_regs[]`; large optional `struct tb_margining` and its debugfs files; top-level init/remove functions for switches, xdomains, services, retimers, and global root.
- Dependencies: debugfs, PM runtime, usercopy helpers, Thunderbolt core, `sb_regs.h`; write paths are compiled only with `CONFIG_USB4_DEBUGFS_WRITE`, margining paths only with `CONFIG_USB4_DEBUGFS_MARGINING`.
- Integration role: operator/developer tooling layer exposing low-level config and signal-integrity instrumentation that the normal runtime path does not expose.
- Risks: intentionally dangerous write interfaces taint the kernel and permit direct hardware mutation. Parsing is line-oriented and forgiving, so malformed user input can partially apply writes before failure. Margining code temporarily disables CLx and drives hardware tests; misuse can disrupt links. `sb_regs_write()` appears to compare `bytes_read` against `sb_regs->size` instead of the matched register’s size, which would be a visible bug if sizes differ.
- Study notes: dump formats are structured for round-tripping with the write paths (`offset ... value` style). Margining support tracks both hardware and software modes, BER contour selection, lane selection, eye selection for Gen4, and result decoding into human-readable units.
