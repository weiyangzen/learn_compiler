# Research: sources/bpf-next/drivers/misc/sram-exec.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/sram-exec.c`
- Purpose: helper layer for “protect-exec” SRAM partitions, allowing code copy into SRAM while preserving W^X outside the copy window.
- Important symbols: global protected-pool list `exec_pool_list`; exported API `sram_exec_copy()`; validation helper `sram_check_protect_exec()`.
- Core flow: protected partitions are registered via `sram_add_protect_exec()`. `sram_exec_copy()` finds the matching partition for a `gen_pool`, validates the destination range, flips the mapped pages to NX+RW, copies using `fncpy()`, then restores ROX.
- Dependencies: generic allocator pools (`gen_pool`), page attribute APIs (`set_memory_nx`, `set_memory_rw`, `set_memory_rox`), arch hook `fncpy()`, and local SRAM partition structures from `sram.h`.
- Integration role: this is optional glue behind `CONFIG_SRAM_EXEC`; the main SRAM driver calls its registration hooks when a DT block is marked `protect-exec`.
- Risks: list lookup is linear and global; failures after `set_memory_nx()`/`set_memory_rw()` do not attempt rollback beyond unlocking, so page attributes may stay in an unexpected state if `set_memory_rox()` fails.
- Study notes: this file does not allocate executable SRAM itself; it only manages attribute transitions for pools already created by `sram.c`.
