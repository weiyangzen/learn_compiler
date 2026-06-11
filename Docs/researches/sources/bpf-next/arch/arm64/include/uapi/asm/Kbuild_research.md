# Research: sources/bpf-next/arch/arm64/include/uapi/asm/Kbuild

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/Kbuild`
Purpose: UAPI export/build manifest for arm64 asm headers.

Important symbols/configuration: exports `unistd_64.h` via `syscall-y`; reuses generic `kvm_para.h` via `generic-y`.

Dependencies/integration: consumed by kernel header installation/build system.

Risks/study notes: small but determines what userspace-visible headers get installed/generated.
