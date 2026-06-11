# Research: sources/bpf-next/arch/arm/mach-omap2/omap-secure.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap-secure.h`
- Purpose: constants and prototypes for secure monitor, HAL/PPA services, and secure memory handling.
- Important symbols: API return codes, flag constants, secure RAM sizes, HAL/PPA service indices, RX-51 service IDs, `optee_available`.
- Integration role: shared ABI header for C and assembly secure-call paths across PM, SMP, and platform code.
- Risks/study notes: service IDs are hard-coded firmware ABI; wrong pairing with silicon/ROM would fail silently except for warnings.
