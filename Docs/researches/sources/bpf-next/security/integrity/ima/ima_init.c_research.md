# Research: sources/bpf-next/security/integrity/ima/ima_init.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_init.c`
- Performs runtime subsystem initialization after LSM hook registration.
- `ima_init()` gets the default TPM, initializes the IMA keyring, crypto, templates, kexec restore, invalidation digests, boot aggregate, policy, securityfs, key queue, reboot notifier, and a critical-data measurement of `UTS_RELEASE`.
- `ima_add_boot_aggregate()` constructs the first measurement list entry using `boot_aggregate_name`, optionally hashing TPM PCR state and storing it into the configured measure PCR.
- Optional `ima_load_x509()` temporarily masks appraisal policy while loading the configured `.ima` certificate and EVM key.
- Risks/study notes: boot aggregate is intended to be first in the measurement list; initialization ordering matters because later subsystems assume template/crypto/policy state already exists.
