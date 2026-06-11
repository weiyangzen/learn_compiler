# Research: sources/bpf-next/security/ipe/Kconfig

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/Kconfig`
- Purpose: build-time configuration surface for the Integrity Policy Enforcement LSM.
- Important symbols/config: top-level `SECURITY_IPE`; embedded boot policy path `IPE_BOOT_POLICY`; optional signature verification against secondary/platform keyrings; property toggles for dm-verity and fs-verity features; `SECURITY_IPE_KUNIT_TEST`.
- Dependencies/config: requires `SECURITYFS`, `AUDIT`, `AUDITSYSCALL`; selects SHA-256, PKCS7 parsing, and system data verification; property options follow `DM_VERITY`, `FS_VERITY`, and signature-related configs.
- Integration role: shapes both compiled feature set and runtime policy language surface.
- Risks/study notes: property keywords in parser/audit/eval must stay aligned with these config gates; boot policy embeds a file path into the build, not a runtime lookup.
