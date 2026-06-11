# Research: sources/bpf-next/arch/mips/alchemy/common/prom.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/prom.c`
Purpose: minimal PROM/bootloader interface for Alchemy boards, covering argv/env parsing, command line assembly, RAM sizing, and optional Ethernet MAC extraction.

Important symbols/configuration: globals `prom_argc`, `prom_argv`, `prom_envp`; `prom_init_cmdline()` concatenates argv into `arcs_cmdline`; `prom_getenv()` supports both YAMON `name`,`value` pairs and U-Boot `name=value`; `prom_init()` defaults memory to `64MB` if `memsize` env parsing fails; `prom_get_ethernet_addr()` parses `ethaddr` from env or cmdline.

Dependencies: MIPS firmware argument globals `fw_arg0..2`, memblock allocator, and shared kernel command-line buffer `arcs_cmdline`.

Integration role: early boot firmware handoff; later platform code uses `prom_get_ethernet_addr()` to seed network-device MAC addresses.

Risks: memory sizing trusts bootloader-supplied `memsize`; MAC parsing is permissive and does not validate format beyond nibble conversion; `str2hexnum()` returns `0` on invalid characters.

Study notes: useful because some later board code depends on bootloader environment rather than device tree or NVMEM.
