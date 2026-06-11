# Research: sources/bpf-next/arch/riscv/kernel/pi/pi.h

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/pi/pi.h`
- Purpose: declarations for the prefixed early PIE helper functions.
- Important symbols: prototypes for KASLR seed, SATP mode, and ISA-matching helpers.
- Dependencies: none beyond basic types.
- Integration role: shared header for the `pi/` sources so functions can be referenced before objcopy prefixes them.
- Risks: comments note the declarations exist partly to satisfy LLVM warnings.
- Study notes: this header describes the pre-objcopy symbol names, not the final `__pi_*` names.
