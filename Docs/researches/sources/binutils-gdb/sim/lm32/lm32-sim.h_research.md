# Research: sources/binutils-gdb/sim/lm32/lm32-sim.h

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/lm32-sim.h`
Purpose: handwritten LM32 simulator constants for CSR numbering and exception IDs.

Important symbols/configuration: CSR indexes such as `LM32_CSR_IE`, `LM32_CSR_IM`, `LM32_CSR_IP`, `LM32_CSR_EBA`; exception IDs such as `LM32_EID_BREAKPOINT`, `LM32_EID_INTERRUPT`, `LM32_EID_SYSTEM_CALL`.

Dependencies: `sim/sim-lm32.h`.

Integration role: shared constants used by device models, trap/exception logic, and register access code.

Risks: these integer constants are architectural ABI inside the simulator; mismatches against ISA documentation or GDB register expectations would be systemic.

Study notes: `LM32_CSR_EBA` is especially important because `dv-lm32cpu.c` vectors interrupts through it.
