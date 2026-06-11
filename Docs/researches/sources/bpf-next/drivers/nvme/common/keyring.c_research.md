# Research: sources/bpf-next/drivers/nvme/common/keyring.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvme/common/keyring.c`
- Purpose: defines the NVMe TLS PSK key type and the global `.nvme` keyring, plus lookup/refresh/default-selection helpers.
- Important symbols/config: `nvme_keyring_id()`, `nvme_tls_key_lookup()`, `nvme_tls_psk_refresh()`, `nvme_tls_psk_default()`, private key type `psk`.
- Dependencies/integration: used by host TLS/authentication flows; key descriptions encode PSK version, generated/retained flag, hash/cipher ID, host NQN, subsystem NQN, and optionally digest.
- Risks/study notes: default-PSK selection is policy encoded in `nvme_tls_psk_prio[]` and prefers retained over generated, version 1 over version 0, and SHA-384 over SHA-256. Match logic is description-prefix based, so identity string format stability matters.
