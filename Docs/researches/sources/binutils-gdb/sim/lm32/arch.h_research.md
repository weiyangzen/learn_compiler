# Research: sources/binutils-gdb/sim/lm32/arch.h

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/arch.h`
Purpose: machine-generated LM32 architecture constants and small enums used by the simulator/model code.

Important symbols/configuration: `TARGET_BIG_ENDIAN 1`; word/address typedef aliases `WI`, `UWI`, `AI`, `IAI`; `MODEL_TYPE` currently only `MODEL_LM32`; `UNIT_TYPE` currently only `UNIT_LM32_U_EXEC`.

Dependencies: none beyond the types expected by surrounding CGEN-generated code.

Integration role: defines the machine/model namespace consumed by generated decode, model, and execution support.

Risks: endianness is fixed here; extending model/unit support requires regenerated code across the backend, not just local edits.

Study notes: the tiny enum sets show this backend currently models a single machine and a single execution unit.
