# Research: sources/bpf-next/drivers/mtd/nand/raw/nandsim.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nandsim.c`
- Purpose/integration: full NAND flash simulator module with a software command/state machine, optional file-backed storage, injected wear/failure models, partitions, BBT options, and a controller `->exec_op()` implementation.
- Important symbols/deps: `struct nandsim` (geometry, registers, lines, storage, cache-file state), `ops[]` state-transition table, `ns_find_operation()`, `ns_do_state_action()`, `{ns_nand_read,write}_{byte,buf}()`, `ns_exec_op()`, `ns_init_module()`. Exposes many module parameters (`id_bytes`, delays, `badblocks`, `weakblocks`, `weakpages`, `gravepages`, `bitflips`, `cache_file`, `bbt`, `bch`) and debugfs wear reporting.
- Risks/study notes: 16-bit mode is explicitly marked untested; sequential cached read variants are rejected in `check_only` because the state machine cannot disambiguate them. Error injection is broad and intentionally mutates read/write/erase semantics, so behavior is far from a “clean” NAND model when those knobs are used.
