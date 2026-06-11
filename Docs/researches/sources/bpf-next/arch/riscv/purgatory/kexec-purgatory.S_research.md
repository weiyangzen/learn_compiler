# Research: sources/bpf-next/arch/riscv/purgatory/kexec-purgatory.S

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/riscv/purgatory/kexec-purgatory.S`
- Purpose: packages the linked purgatory blob as binary data in the kernel image and exposes its size.
- Important symbols: `kexec_purgatory` is an `.incbin` of `arch/riscv/purgatory/purgatory.ro`; `kexec_purgatory_size` exports the blob length.
- Dependencies: assumes the purgatory build already produced `purgatory.ro`.
- Integration/risk/study notes: this is binary-tooling glue; correctness is entirely about section contents and exact size accounting.
