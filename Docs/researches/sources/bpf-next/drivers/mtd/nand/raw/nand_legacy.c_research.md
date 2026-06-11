# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_legacy.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_legacy.c`
- Purpose/integration: legacy fallback layer for raw NAND when a controller does not provide `->exec_op()`. It installs default byte/buffer I/O, chip select, command sequencing, and wait logic, and switches between small-page (`nand_command`) and large-page (`nand_command_lp`) flows.
- Important symbols/deps: `nand_read/write_{byte,buf}{,16}`, `nand_wait_ready()`, `nand_wait()`, `nand_legacy_set_defaults()`, `nand_legacy_adjust_cmdfunc()`, `nand_legacy_check_hooks()`. Depends on `chip->legacy.{cmd_ctrl,dev_ready,write_buf,...}`, generic op helpers like `nand_status_op()`/`nand_read_data_op()`, and ONFI timing access in `nand_ccs_delay()`.
- Risks/study notes: 16-bit helpers cast byte buffers to `u16 *` and operate on `len >> 1`, so odd-length callers are fragile; invalid chip selects hit `BUG()`. Timeout handling is split between ready/busy pin and status polling, and this whole path is intentionally bypassed once `nand_has_exec_op(chip)` is true.
