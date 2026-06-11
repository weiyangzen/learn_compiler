# Research: sources/bpf-next/arch/arm/common/secure_cntvoff.S

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/secure_cntvoff.S`
Purpose: Secure-mode helper to zero `CNTVOFF` from monitor mode on CPUs with virtualization extensions.

Important symbols/configuration: `secure_cntvoff_init` enters `MON_MODE`, sets `SCR.NS`, writes `CNTVOFF = 0` via `mcrr p15, 4, ... c14`, restores secure state, returns to SVC.

Dependencies/integration: Intended for early boot/platform code that can legally execute monitor-mode instructions.

Risks/study notes: Assumes monitor-mode access and virtualization extension presence; on TrustZone-managed systems, secure firmware may need to own this instead.
