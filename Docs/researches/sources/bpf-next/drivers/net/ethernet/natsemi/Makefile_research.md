# Research: sources/bpf-next/drivers/net/ethernet/natsemi/Makefile

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/natsemi/Makefile`
- Purpose: Builds the various NatSemi drivers selected in Kconfig.
- Important symbols/configuration: Adds `macsonic.o`, `jazzsonic.o`, `natsemi.o`, `ns83820.o`, and `xtsonic.o` under their respective config symbols.
- Dependencies: Matching Kconfig symbols.
- Integration role: Confirms `jazzsonic.c` compiles as its own object but also includes shared SONIC logic from `sonic.c`.
- Risks: None.
- Study notes: The shared SONIC implementation pattern matters when reading `jazzsonic.c`.
