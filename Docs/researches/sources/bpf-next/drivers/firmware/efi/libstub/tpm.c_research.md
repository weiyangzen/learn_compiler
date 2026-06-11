# Research: sources/bpf-next/drivers/firmware/efi/libstub/tpm.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/tpm.c`
- Purpose: enable reset-attack mitigation and retrieve TPM/CC event logs into Linux EFI config tables.
- Important symbols/config: `efi_enable_reset_attack_mitigation()`, `efi_retrieve_eventlog()`, `efi_retrieve_tcg2_eventlog()`.
- Dependencies: EFI variable services, TPM2/CC measurement protocols, final-events tables, TPM event-log size decoders.
- Integration role: preserves firmware measurement logs for later kernel/user-space consumers and sets reboot-time RAM wiping requests when configured.
- Risks/study notes: event-log size calculation for TCG2 depends on parsing variable-length entries correctly; retrieval silently exits if protocols or logs are unavailable.
