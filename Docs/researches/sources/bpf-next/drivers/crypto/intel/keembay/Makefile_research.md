# Research: sources/bpf-next/drivers/crypto/intel/keembay/Makefile

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/keembay/Makefile`
Purpose: build rules for Keem Bay OCS crypto drivers.

Important symbols/configuration:
- AES/SM4 module: `keembay-ocs-aes-objs := keembay-ocs-aes-core.o ocs-aes.o`
- ECC module: `keembay-ocs-ecc.o`
- HCU module: `keembay-ocs-hcu-objs := keembay-ocs-hcu-core.o ocs-hcu.o`

Dependencies:
- Mirrors the Kconfig symbols.

Integration role:
- Splits each subsystem into a Crypto API “core” file plus lower-level MMIO/DMA helper file where applicable.

Risks:
- None visible.

Study notes:
- AES and HCU are intentionally layered into core + hardware backend.
