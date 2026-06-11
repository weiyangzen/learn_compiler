# Research: sources/bpf-next/security/integrity/evm/Makefile

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/evm/Makefile`
Purpose: build glue for EVM.

Important symbols/configuration:
- `obj-$(CONFIG_EVM) += evm.o`
- Base objects: `evm_main.o evm_crypto.o evm_secfs.o`
- Optional POSIX ACL support: `evm-$(CONFIG_FS_POSIX_ACL) += evm_posix_acl.o`

Dependencies:
- Fully Kconfig-driven.

Integration role:
- Defines the EVM binary composition and whether ACL helper logic is linked.

Risks:
- None beyond config-driven feature presence.

Study notes:
- Core behavior is split cleanly into policy/hooks, crypto/HMAC, and securityfs UI.
