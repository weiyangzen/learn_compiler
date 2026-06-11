# Research: sources/bpf-next/drivers/firmware/efi/libstub/Makefile

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/Makefile`
- Purpose: specialized build rules for EFI stub code that executes pre-kernel, often with MMU disabled or unusual relocation constraints.
- Important build features: strips ftrace/stack protector/SCS/CFI/LTO, marks objects freestanding, controls arch-specific PIC/PIE flags, builds `.stub.o` copies via `objcopy`, and verifies absence of forbidden absolute relocations.
- Dependencies/config tie-ins: conditional arch object sets (`arm32-stub.o`, `arm64.o`, `x86-stub.o`, `riscv-stub.o`, etc.), optional `fdt.o`, `zboot` pieces, unaccepted-memory helpers.
- Integration role: ensures stub objects are linked in a way compatible with firmware execution rather than normal kernel execution.
- Risks/study notes: relocation filtering is architecture-specific and central to stub correctness. Section rewriting/prefixing on ARM64/RISC-V/LoongArch is a major ABI detail.
