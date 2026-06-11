# Research: sources/bpf-next/arch/sh/boards/mach-sdk7786/sram.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/sram.c`
Purpose: optional registration of a small FPGA SRAM window into the generic SRAM pool. Important symbols: `fpga_sram_init()` enables `LCLASR_FRAMEN`, derives the mapped area from `LCLASR_FPGA_SEL_*`, ioremaps a 2 KiB top-of-area window, and calls `gen_pool_add(sram_pool, ...)`. Dependencies/integration: builds only with `CONFIG_HAVE_SRAM_POOL`, and assumes FPGA access is already alive. Risks/study: the physical location is computed from FPGA mapping bits, so this is very board/FPGA-layout specific.
