# Research: sources/bpf-next/drivers/clk/socfpga/clk.h

Source group: `group-001181-e0c91de4402d`
Grouped report: `Docs/researches/groups/group-001181-e0c91de4402d_research.md`

## `sources/bpf-next/drivers/clk/socfpga/clk.h`
Purpose: shared declarations and register-layout constants for SoCFPGA clock code.

Important symbols/configuration: manager offsets (`CLKMGR_CTRL`, `CLKMGR_BYPASS`, `CLKMGR_L4SRC`, `CLKMGR_PERPLL_SRC`), helper macros for SDMMC sysmgr programming, global base pointers `clk_mgr_base_addr` / `clk_mgr_a10_base_addr`, and lightweight structs `socfpga_pll`, `socfpga_gate_clk`, `socfpga_periph_clk`.

Dependencies/integration: includes CCF definitions from `<linux/clk-provider.h>`; prototypes older SoCFPGA and Arria10 init functions used by `clk.c`.

Risks: global MMIO base pointers imply shared mutable state across implementation files; `streq` is a raw `strcmp` wrapper with no NULL protection.

Study notes: this header defines the legacy data model; the real behavior lives in implementation files not shown here.
