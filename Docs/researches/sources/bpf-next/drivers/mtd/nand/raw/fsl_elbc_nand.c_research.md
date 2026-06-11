# Research: sources/bpf-next/drivers/mtd/nand/raw/fsl_elbc_nand.c

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/fsl_elbc_nand.c`
- Purpose: Freescale eLBC FCM NAND controller driver using the legacy `cmdfunc` NAND interface and controller-managed page/OOB buffers.
- Important symbols/config: `struct fsl_elbc_mtd` is per-chip/bank state; `struct fsl_elbc_fcm_ctrl` is shared controller state with buffer cursoring, status, MDR/FMR bookkeeping, and per-bank chip pointers.
- Core logic: `fsl_elbc_cmdfunc()` translates NAND commands into FIR/FCR/FBAR/FPAR/FBCR programming; `fsl_elbc_run_command()` triggers LSOR and waits for IRQ completion; HW ECC page read/write hooks (`fsl_elbc_read_page()`, `fsl_elbc_write_page()`) rely on controller ECC and `LTECCR`.
- Integration role: probe matches a DT resource to an eLBC bank, initializes shared controller once, calls `nand_scan()`, then registers partitions via `mtd_device_parse_register()`.
- Dependencies: `asm/fsl_lbc.h` register definitions, global `fsl_lbc_ctrl_dev`, NAND core BBT support, OF/platform resource lookup, interrupt-driven local bus controller state.
- Risks/study notes: only 512/2048-byte page sizes are accepted; multi-chip-per-bank is unsupported; ECC correction accounting is coarse (`max_bitflips` becomes 1 when LTECCR reports corrected sectors); write path depends on exact SEQIN/PAGEPROG buffer indexing.
