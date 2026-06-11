# Research: sources/bpf-next/drivers/net/ethernet/faraday/Makefile

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/faraday/Makefile`
- Purpose: build glue for the Faraday subtree.
- Important configuration: `ftgmac100.o` is tied to `CONFIG_FTGMAC100`, `ftmac100.o` to `CONFIG_FTMAC100`.
- Integration role: simple Kbuild mapping from config symbols to objects.
- Study notes: no per-feature split objects; `ftgmac100.c` carries all major logic.
