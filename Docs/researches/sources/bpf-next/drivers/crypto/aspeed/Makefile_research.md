# Research: sources/bpf-next/drivers/crypto/aspeed/Makefile

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/aspeed/Makefile`
Purpose: build wiring for the Aspeed crypto subsystem. Important configuration: `aspeed_crypto.o` always includes `aspeed-hace.o` plus optional hash/crypto objects based on Kconfig, while `aspeed-acry.o` is added separately when RSA support is enabled. Study note: the split confirms HACE and ACRY are independent sub-engines under the same top-level config.
