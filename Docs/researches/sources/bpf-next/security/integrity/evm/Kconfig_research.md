# Research: sources/bpf-next/security/integrity/evm/Kconfig

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/evm/Kconfig`
Purpose: Kconfig for the Extended Verification Module.

Important symbols/configuration:
- Root option: `EVM`.
- Behavior toggles: `EVM_ATTR_FSUUID`, `EVM_EXTRA_SMACK_XATTRS`, `EVM_ADD_XATTRS`, `EVM_LOAD_X509`.
- Certificate path string: `EVM_X509_PATH`.

Dependencies:
- Pulls in keys, encrypted keys, HMAC/SHA1/hash info, security path hooks, and optionally trusted keyring support.

Integration role:
- Controls whether EVM is built, whether HMAC includes filesystem UUID, whether extra protected xattrs can be added at runtime, and whether the `.evm` keyring is populated from a configured X.509 file.

Risks:
- Help text warns that changing HMAC input set requires relabeling existing filesystems.
- Runtime xattr extensibility (`EVM_ADD_XATTRS`) widens configuration surface.

Study notes:
- `EVM_ATTR_FSUUID` directly changes the HMAC input material.
