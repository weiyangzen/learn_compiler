# Research: sources/bpf-next/drivers/ata/pata_parport/frpw.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/frpw.c`
Freecom Power adapter backend, supporting several transfer modes and distinguishing Xilinx vs ASIC implementations. Key logic is `frpw_test_pnp()` for chip identification, `frpw_test_proto()` for mode gating and validation, and `frpw_read_block_int()`/`frpw_write_block()` for the mode-specific transfer engines. It depends on `pi->private` to cache both port and chip-type information, plus the shared `pi_protocol` registration path. Risks/study notes: the `pi->private = chip + 2*port` encoding is intentionally hacky and easy to misuse; optional `FRPW_HARD_RESET` can reset shared parallel-bus state; mode availability differs by chip family and is enforced by probe-time logic.
