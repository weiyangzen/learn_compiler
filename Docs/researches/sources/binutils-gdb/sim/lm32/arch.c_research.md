# Research: sources/binutils-gdb/sim/lm32/arch.c

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/arch.c`
Purpose: machine-generated declaration of the supported LM32 simulator machine list.

Important symbols/configuration: `lm32_sim_machs[]` conditionally includes `&lm32_mach` when `HAVE_CPU_LM32BF` is enabled.

Dependencies: `sim-main.h`, BFD, and the externally defined `lm32_mach`.

Integration role: plugs available LM32 machine descriptions into generic simulator setup.

Risks: minimal code, but machine availability is entirely compile-time gated; if `HAVE_CPU_LM32BF` is not defined, the list is empty.

Study notes: this is the architecture-level companion to generated CPU-specific headers and decode tables.
