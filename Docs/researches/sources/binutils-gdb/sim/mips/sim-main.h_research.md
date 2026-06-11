# Research: sources/binutils-gdb/sim/mips/sim-main.h

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mips/sim-main.h`
Primary MIPS simulator internal ABI: CPU/state structs, register layout, status/cause bits, exception codes, memory-access macros, FPU/MDMX interfaces, and pending-write machinery.

Important symbols/configuration:
- `struct mips_sim_cpu` defines architectural state: GPRs, CP0-ish slots, FPR storage/state, MDMX accumulator, pending queue, LLBit, exception snapshots
- Key register macros: `GPR`, `PC`, `SR`, `CAUSE`, `EPC`, `Debug`, `DEPC`, `DSPCR`, `FGR`, `FPR_STATE`
- Exception and status definitions: `enum ExceptionCause`, `status_*`, `cause_*`
- Execution helpers: `ENGINE_ISSUE_PREFIX_HOOK`, `PENDING_*`, `LoadMemory`, `StoreMemory`, `IMEM*`, `SignalException*`
- Declares the FP, MDMX, monitor, coprocessor, and microMIPS helper APIs consumed across the simulator

Dependencies/integration:
- Depends on `sim-basics.h`, `sim-base.h`, BFD ELF headers, FPU support headers, ALU headers
- Serves as the contract between handwritten runtime code and generated instruction engines

Risks:
- Very macro-heavy; behavior is spread across inline expansions and shared names like `CPU`, `SD`, `cia`
- Register numbering and several architectural assumptions are hardcoded
- Duplicate macro definitions for some status bits indicate legacy layering
- Many helpers assume correct calling context rather than type-safe encapsulation

Study notes:
- Best starting point for understanding simulator state layout
- Follow `struct mips_sim_cpu`, then `SignalException*`, `LoadMemory`/`IMEM*`, then pending-write macros
