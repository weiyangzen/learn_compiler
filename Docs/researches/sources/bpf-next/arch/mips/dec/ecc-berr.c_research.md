# Research: sources/bpf-next/arch/mips/dec/ecc-berr.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/dec/ecc-berr.c`
- Purpose: ECC-aware bus error handler for DEC systems with KN02/KN03/KN05-style memory error logic, supporting both exception and interrupt contexts.
- Important symbols: `dec_ecc_be_handler`, `dec_ecc_be_interrupt`, `dec_ecc_be_init`, private backend `dec_ecc_be_backend`, and platform init helpers `dec_kn02_be_init` / `dec_kn03_be_init`.
- Dependencies/config: DEC platform register definitions from `kn02.h`, `kn03.h`, `kn05.h`, `ecc.h`; uses ratelimiting, IRQ register access, trap helpers, and low-level MMIO ack semantics.
- Integration role: decodes hardware-reported timeout/overrun/ECC conditions, chooses fixup/fatal/discard actions, and performs ECC-correcting rewrites for certain single-bit cases.
- Risks: heavily hardware-specific syndrome tables and address adjustments; asynchronous interrupt path may have weak process attribution and falls back to fatal `die()` on unhandled cases.
- Study notes: the backend distinguishes CPU vs DMA, read vs write, and ECC vs non-ECC paths; single-bit ECC correction triggers a read-modify-write rewrite before acknowledging the error.
