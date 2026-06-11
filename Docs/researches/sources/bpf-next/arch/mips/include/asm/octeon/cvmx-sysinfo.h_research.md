# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-sysinfo.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-sysinfo.h`
Purpose: runtime system/board information contract populated from the bootloader. Important symbols: `struct cvmx_sysinfo` with DRAM sizing, memory descriptor address, heap/stack bounds, `cvmx_coremask`, clocks, board identity, MAC pool, compact flash/LED physical addresses, and `cvmx_sysinfo_get()`.

Dependencies/integration: used widely by CVMX helpers such as timeout computations (`cpu_clock_hz`) and board/platform setup. Risks/study notes: comments explicitly distinguish physical versus virtual fields, and some fields are only minimally required when Linux/U-Boot reuse executive helpers.
