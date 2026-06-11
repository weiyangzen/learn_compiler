# Research: sources/bpf-next/drivers/mtd/nand/raw/fsl_ifc_nand.c

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/fsl_ifc_nand.c`
- Purpose: Freescale IFC NAND controller driver, similar in shape to eLBC but using IFC-specific FIR/FCR/runtime/global register blocks and stronger hardware ECC modes.
- Important symbols/config: `struct fsl_ifc_mtd` stores bank/buffer mapping; global/shared `ifc_nand_ctrl` tracks active transfer state, ECC-read mode, max bitflips, and per-bank chip pointers.
- Core logic: `fsl_ifc_cmdfunc()` emits IFC command sequences for read/program/erase/status/param; `fsl_ifc_run_command()` starts the NAND machine, waits for controller events, and harvests ECC status from `nand_eccstat[]`; `check_erased_page()` compensates for erased-page false uncorrectables.
- Integration role: probe resolves DT resource to IFC chip-select bank, sets up interrupts/events, scans NAND, and registers parsed partitions; attach chooses HW ECC from CSOR decode bits or falls back to software Hamming.
- Dependencies: `linux/fsl_ifc.h`, controller-global `fsl_ifc_ctrl_dev`, OF resource matching, raw NAND core, `readx_poll_timeout()` for SRAM init on newer IFC versions.
- Risks/study notes: shared global controller state means concurrency is controller-wide; page size/buffer geometry comes from CSOR and affects `bufnum_mask`; removed path decrements `counter`, but probe does not visibly increment it in this file, so lifetime accounting is worth checking in the wider subsystem.
