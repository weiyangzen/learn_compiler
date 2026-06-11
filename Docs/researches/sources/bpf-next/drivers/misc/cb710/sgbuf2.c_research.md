# Research: sources/bpf-next/drivers/misc/cb710/sgbuf2.c

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/cb710/sgbuf2.c`
- Purpose: Scatter-gather iterator helpers that read/write 32-bit words across potentially unaligned SG segments for CB710 users.
- Important symbols/config:
  - `cb710_sg_dwiter_read_next_block()` returns the next dword, padding with zeros past buffer end.
  - `cb710_sg_dwiter_write_next_block()` writes the next dword, discarding bytes beyond buffer end.
  - Internal helpers handle alignment-sensitive fast path vs copy-based slow path.
- Dependencies/integration:
  - Uses `sg_mapping_iter`; exported for other CB710 slot drivers.
- Risks:
  - Correctness depends on `miter->consumed` handling and SG iterator contract.
  - `sg_dwiter_write_slow()` writes via `memcpy(miter->addr, ...)`; readers should verify that this is intended despite not adding `consumed` to destination base.
- Study notes: Good target for careful review if CB710 data corruption appears.
