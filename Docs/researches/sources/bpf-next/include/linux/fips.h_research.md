# Research: sources/bpf-next/include/linux/fips.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/fips.h`
- Purpose: tiny FIPS-mode status and failure-notification interface.
- Important symbols: `fips_enabled`, `fips_fail_notif_chain`, `fips_fail_notify()`.
- Dependencies/integration: only real under `CONFIG_CRYPTO_FIPS`; otherwise `fips_enabled` is a macro constant `0` and notification is a no-op.
- Risks/study notes: consumers must tolerate compile-time stubbing. The notifier chain implies multiple crypto/security subsystems can react to FIPS failure events.
