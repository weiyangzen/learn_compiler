# Research: sources/bpf-next/arch/riscv/include/asm/vdso.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vdso.h`
VDSO boundary declarations and symbol-offset helpers. It exposes page count, generated offset headers, native/compat VDSO start/end symbols, and `VDSO_SYMBOL` logic that selects CFI vs non-CFI offsets when user CFI and ZIMOP are present. Integration role is userland fast-path symbol lookup; risk is generated-offset coupling.
