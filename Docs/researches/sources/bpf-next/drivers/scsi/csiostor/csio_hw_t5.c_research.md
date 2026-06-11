# Research: sources/bpf-next/drivers/scsi/csiostor/csio_hw_t5.c

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_hw_t5.c`
- Purpose: T5-specific hardware backend implementing the `csio_hw_chip_ops` hooks.
- Important symbols/logic: `csio_t5_set_mem_win()` programs PCIe memory windows; `csio_t5_pcie_intr_handler()` decodes PCIe parity/error causes through a local `intr_info[]`; `csio_t5_mc_read()`/`csio_t5_edc_read()` use BIST/backdoor registers to fetch 64-byte aligned memory lines plus ECC; `csio_t5_memory_rw()` exposes windowed firmware memory transfers; `csio_t5_dfs_create_ext_mem()` adds `mc0`/`mc1` debugfs views.
- Dependencies: common MMIO macros from `csio_hw.h`, register definitions from `t4_regs.h`, and `csio_add_debugfs_mem()` from init code.
- Integration role: this file makes debugfs memory dumping and firmware-memory inspection possible on T5 hardware, and it provides the PCIe fatal-error path used by broader interrupt handling.
- Risks: memory access requires strict 32-bit alignment and assumes register semantics are stable; window/aperture calculations are easy to misuse. The EDC helper locally defines missing register-stride macros, which is a maintenance smell because it papers over header incompleteness.
- Study notes: focus on how `chip_memory_rw()` translates abstract memory types (`MEM_EDC0`, `MEM_MC1`, etc.) into BAR-window accesses; that explains debugfs memory exposure and any later firmware dump tooling.
