# Research: sources/bpf-next/include/uapi/linux/pg.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/pg.h`
Purpose: read/write protocol header ABI for the generic parallel-port ATAPI packet driver, with no ioctl surface. Important structs are `pg_write_hdr` and `pg_read_hdr`, plus operation markers `PG_MAGIC`, `PG_RESET`, `PG_COMMAND`, and `PG_MAX_DATA`. Risks/study: command flow is stateful (`write` then immediate `read`, except reset), packet size is fixed at 12 bytes, and the header comments are effectively part of the protocol contract.
