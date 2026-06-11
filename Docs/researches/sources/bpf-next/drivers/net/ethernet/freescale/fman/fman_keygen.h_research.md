# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_keygen.h

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_keygen.h`
Minimal public KeyGen API header.

Important symbols/configuration:
- Opaque forward declarations for `struct fman_keygen` and `struct fman_kg_regs`.
- Declares `keygen_init()` and `keygen_port_hashing_init()`.

Dependencies/integration:
- Consumed by `fman.c` and any code enabling FMan Rx hashing.

Study notes:
- The API is intentionally narrow: initialize the block, then attach a hashing scheme to a port. No query or destroy entry points are exposed here.
