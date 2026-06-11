# Research: sources/binutils-gdb/sim/lm32/cpuall.h

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/cpuall.h`
Purpose: umbrella generated CPU header that conditionally pulls in the LM32 family-specific generated pieces.

Important symbols/configuration: under `WANT_CPU_LM32BF`, it includes `eng.h`, `cpu.h`, and `decode.h`; otherwise it provides minimal fallback `argbuf` and `scache` structs.

Dependencies: generated headers plus external declaration of `lm32_mach`.

Integration role: lets shared code include one header while still getting either the full CPU-specific definitions or a stripped generic view.

Risks: build correctness depends on the right `WANT_CPU_*` defines being present before inclusion; the fallback structs are intentionally incomplete.

Study notes: this header is mostly about compile-time composition, not runtime behavior.
