# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/Makefile

Source group: `group-002439-1b3e1d66960f`
Grouped report: `Docs/researches/groups/group-002439-1b3e1d66960f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/Makefile`
Makefile for the inline IPsec module.

- Adds include paths to Chelsio Ethernet core (`drivers/net/ethernet/chelsio/cxgb4`) and Chelsio crypto code (`drivers/crypto/chelsio`).
- Builds `ch_ipsec.o` from a single object list member: `chcr_ipsec.o`.
- Integration role: indicates `chcr_ipsec.c` depends on symbols/types split across networking and crypto driver trees.
- Risk: this module is tightly coupled to header layout outside its local directory.
- Study notes: the extra include path to `drivers/crypto/chelsio` explains why `chcr_ipsec.h` can use CHCR key-context definitions.
