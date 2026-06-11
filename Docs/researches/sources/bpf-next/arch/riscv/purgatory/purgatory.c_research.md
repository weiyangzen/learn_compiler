# Research: sources/bpf-next/arch/riscv/purgatory/purgatory.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/purgatory/purgatory.c`
- Purpose: runtime integrity check for the kexec transition image.
- Important symbols: `purgatory_sha256_digest` and `purgatory_sha_regions[]` live in `.kexec-purgatory`; `verify_sha256_digest()` hashes all configured regions and compares against the expected digest; `purgatory()` loops forever on mismatch.
- Dependencies: generic purgatory SHA256 support, `linux/purgatory.h`, and linked-in crypto/string routines.
- Integration/risk/study notes: this is intentionally austere; any structure-layout or region-population mismatch breaks boot by design, which is the intended tamper-detection behavior.
