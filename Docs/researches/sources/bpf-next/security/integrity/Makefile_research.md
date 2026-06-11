# Research: sources/bpf-next/security/integrity/Makefile

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/Makefile`
Purpose: build glue for the integrity subsystem and subcomponents.

Important symbols/configuration:
- `obj-$(CONFIG_INTEGRITY) += integrity.o`
- `integrity-y := iint.o` with conditional additions for audit, digsig, asymmetric digsig, platform/machine keyrings, UEFI/IPL/PPC loaders, and `efi_secureboot.o`.
- Explicit note: relative order of `ima/` and `evm/` objects affects LSM order.

Dependencies:
- Driven entirely by Kconfig symbols.

Integration role:
- Defines which integrity support objects exist and preserves ordering-sensitive registration.

Risks:
- Build order matters for LSM ordering of IMA vs EVM.

Study notes:
- This is the map from configuration to concrete integrity feature set.
