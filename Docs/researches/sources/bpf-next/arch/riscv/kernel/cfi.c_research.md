# Research: sources/bpf-next/arch/riscv/kernel/cfi.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/cfi.c`
- Purpose: decodes compiler-emitted CFI trap sequences at `ebreak` sites and reports kernel CFI failures with target/type metadata.
- Important symbols: `decode_cfi_insn()`, `handle_cfi_failure()`.
- Dependencies: `is_cfi_trap()`, `report_cfi_failure*()`, nofault instruction fetch helpers, RISC-V instruction decoders in `asm/insn.h`.
- Integration role: trap handling can call `handle_cfi_failure()` to distinguish intentional CFI traps from generic `ebreak`.
- Risks: tightly coupled to Clang’s emitted instruction sequence; if compiler lowering changes, decode can fail and fall back to `report_cfi_failure_noaddr()`.
- Study notes: expected type is recovered from the `beq` source register; indirect target is recovered from following `jalr`/`c.jalr`.
