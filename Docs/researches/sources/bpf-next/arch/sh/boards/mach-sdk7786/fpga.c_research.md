# Research: sources/bpf-next/arch/sh/boards/mach-sdk7786/fpga.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sdk7786/fpga.c`
Purpose: discover and initialize the SDK7786 FPGA mapping dynamically. Important symbols: `sdk7786_fpga_probe()` scans areas 0..6 for `SRSTR_MAGIC`, `sdk7786_fpga_base` stores the remapped base, and `sdk7786_fpga_init()` prints version/date using BCD conversion. Dependencies/integration: later files access the FPGA through `fpga_read_reg()` / `fpga_write_reg()` and assume this init ran first from `sdk7786_setup()`. Risks/study: a failed probe panics; board correctness depends on the FPGA section mapping registers being trustworthy.
