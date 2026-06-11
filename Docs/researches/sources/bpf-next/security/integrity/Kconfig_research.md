# Research: sources/bpf-next/security/integrity/Kconfig

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/Kconfig`
Purpose: top-level Kconfig for the integrity subsystem and its major feature toggles.

Important symbols/configuration:
- Root option: `INTEGRITY`.
- Signature/key options: `INTEGRITY_SIGNATURE`, `INTEGRITY_ASYMMETRIC_KEYS`, `INTEGRITY_TRUSTED_KEYRING`, `INTEGRITY_PLATFORM_KEYRING`, `INTEGRITY_MACHINE_KEYRING`, `INTEGRITY_CA_MACHINE_KEYRING`, `INTEGRITY_CA_MACHINE_KEYRING_MAX`.
- Platform loading toggles: `LOAD_UEFI_KEYS`, `LOAD_IPL_KEYS`, `LOAD_PPC_KEYS`.
- Audit toggle: `INTEGRITY_AUDIT`.
- Includes child trees: `security/integrity/ima/Kconfig` and `security/integrity/evm/Kconfig`.

Dependencies:
- Pulls in keys, crypto, X.509 parser, firmware/platform keyring prerequisites, and architecture-specific loaders.

Integration role:
- Controls which integrity components and keyring policies are built, including whether EVM/IMA can use asymmetric signatures and platform keys.

Risks:
- Several options alter trust boundaries, especially trusted keyring restrictions and machine/platform keyring behavior.
- Some help text warns that changing algorithms or trust policies affects existing labeled filesystems or boot flows.

Study notes:
- The integrity subsystem is modular; EVM and IMA are configured beneath this file but share these top-level trust primitives.
