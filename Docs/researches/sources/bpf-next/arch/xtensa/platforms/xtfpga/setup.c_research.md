# Research: sources/bpf-next/arch/xtensa/platforms/xtfpga/setup.c

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/setup.c`
- Purpose: XTFPGA board initialization, with separate OF and non-OF paths.
- Important symbols/config: restart/poweroff handlers, optional `platform_calibrate_ccount()`, `xtfpga_clk_setup()` registered via `CLK_OF_DECLARE`, `update_local_mac()` mutating DT property bytes from DIP switches, and fallback platform devices for `ethoc`, `c67x00`, and `serial8250`.
- Dependencies: sys-off API, OF/clock/provider APIs, platform resource/device APIs, LCD helpers, board MMIO registers, and in non-OF mode `ethoc`/`c67x00` platform data structures.
- Integration role: for DT systems it publishes a fixed-rate clock provider and patches the Ethernet node MAC; for non-DT systems it instantiates platform devices and populates runtime clock/MAC fields from FPGA registers.
- Risks/study notes: registration return values are mostly ignored; `update_local_mac()` overwrites only the last MAC byte; non-OF path assigns `hwaddr[5] = *(u32 *)DIP_SWITCHES_VADDR`, truncating to one byte by structure type; comments and identifiers still mix `xtfpga` and `xtavnet`.
