# Research: sources/bpf-next/arch/mips/include/asm/bootinfo.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/bootinfo.h`
Purpose: central boot/firmware/platform state declarations and machine-ID definitions for MIPS. Key symbols: machine-type enums/macros, `mips_machtype`, `system_type`, `arcs_cmdline`, `fw_arg0..3`, `get_fdt()`, `plat_get_fdt()`, `plat_mem_setup()`, `prom_init()`. Dependencies/integration: shared by virtually every platform bring-up path; `get_fdt()` encodes the precedence of appended DTB, UHI-provided DTB, then builtin DTB. Risks/study: machine IDs are grouped by platform family rather than globally unique semantics; global firmware args are raw bootloader ABI state.
