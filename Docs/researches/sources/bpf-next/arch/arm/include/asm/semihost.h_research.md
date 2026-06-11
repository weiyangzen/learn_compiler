# Research: sources/bpf-next/arch/arm/include/asm/semihost.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/semihost.h`
Purpose: minimal semihosting console output helper for early UART-like output. Key symbols/config: `SEMIHOST_SWI` differs for Thumb-2 vs ARM, `smh_putc()` issues `svc` with semihost op 3. Dependencies/integration: used by semihosted earlycon/debug paths. Risks/study notes: assumes semihosting ABI and clobbers `r0/r1`; extremely environment-specific.
