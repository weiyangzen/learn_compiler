# Research: sources/bpf-next/arch/x86/boot/compressed/sev.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/sev.c`
Compressed-boot SEV/SNP bring-up code: it manages the temporary GHCB page, SNP page-state transitions, CC blob discovery, SEV capability checks, GHCB protocol negotiation, SNP feature validation, and identity-map preparation for CPUID/CC blob access. It includes shared startup logic from `sev-shared.c`, uses EFI/setup-data lookup paths, and writes MSRs/uses `VMGEXIT`; study focus should be the sequencing in `sev_enable()` and the split between early detection, GHCB setup, SNP verification, and later shutdown of decrypted GHCB mappings.
