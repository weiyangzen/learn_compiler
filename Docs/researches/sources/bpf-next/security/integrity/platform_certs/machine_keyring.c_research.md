# Research: sources/bpf-next/security/integrity/platform_certs/machine_keyring.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/platform_certs/machine_keyring.c`
- Purpose: initializes and populates the machine keyring, with UEFI-specific policy on whether MOK keys are trusted there.
- Important symbols: `machine_keyring_init()`, `add_to_machine_keyring()`, `uefi_check_trust_mok_keys()`, cached `trust_moklist()`, and exported `imputed_trust_enabled()`.
- Dependencies/config: integrity keyring init/load APIs, EFI MOKvar table lookup, and optional fallback to platform keyring.
- Integration role: separate trust domain for machine keys, especially MOK-derived keys when explicitly trusted.
- Risks/study notes: failed machine-keyring restriction checks may silently fall back into platform keyring when configured; trust of imputed MOK keys is cached on first check.
