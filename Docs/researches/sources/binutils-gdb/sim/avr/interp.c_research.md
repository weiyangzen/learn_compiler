# Research: sources/binutils-gdb/sim/avr/interp.c

Source group: `group-000594-e73382b89608`
Grouped report: `Docs/researches/groups/group-000594-e73382b89608_research.md`

## `sources/binutils-gdb/sim/avr/interp.c`
Purpose: main AVR interpreter backend implementing decode, execution, memory/register access, simulator lifecycle, and integration with the generic sim framework.

Important symbols/configuration:
- Memory model:
  - `flash[MAX_AVR_FLASH]` stores instruction words plus lazy decode metadata.
  - `sram[MAX_AVR_SRAM]` stores data memory and register file.
  - `SRAM_VADDR` maps ELF data-space addresses into simulator SRAM space.
- Architectural constants:
  - register numbers `AVR_SREG_REGNUM`, `AVR_SP_REGNUM`, `AVR_PC_REGNUM`
  - memory-mapped register addresses `SREG`, `REG_SP`, `EIND`, `RAMPZ`, `REGX/Y/Z`
  - special I/O ports `STDIO_PORT`, `EXIT_PORT`, `ABORT_PORT`
- Decode/execute pipeline:
  - `enum avr_opcode` is the internal predecode opcode set.
  - `struct avr_insn_cell` caches raw opcode plus decoded kind and auxiliary byte `r`.
  - `decode()` classifies instructions and sometimes precomputes per-op metadata into `flash[pc].r`.
  - `step_once()` executes a single instruction, updates PC/cycles, and halts via `sim_engine_halt` on traps/errors.
- State helpers:
  - register/immediate field extractors (`get_r`, `get_d`, `get_K`, `get_q`, etc.)
  - word read/write helpers on SRAM
  - flag update helpers for logic/add/sub instructions
  - `do_call()`, `get_insn_length()`, `get_z()`, `get_lpm()`, `gen_mul()`
- Simulator API hooks:
  - `sim_engine_run`, `sim_write`, `sim_read`
  - register callbacks `avr_reg_store` / `avr_reg_fetch`
  - PC callbacks `avr_pc_get` / `avr_pc_set`
  - lifecycle `sim_open`, `sim_create_inferior`, `free_state`

Dependencies:
- GDB/sim infrastructure: `defs.h`, `sim/sim.h`, `sim-main.h`, `sim-base.h`, `sim-options.h`, `sim-signal.h`
- BFD: `bfd.h`, `bfd_get_start_address`, `bfd_get_mach`
- libc/libiberty: `string.h`, `libiberty.h`
- AVR-specific state definitions from `"avr-sim.h"`

Integration role:
- This is the actual AVR backend implementation behind the generic simulator frontend.
- `sim_open()` allocates AVR-specific state, parses sim options, analyzes the program image, configures callbacks, and zeroes memory.
- `sim_create_inferior()` seeds the initial PC and determines whether the target needs 22-bit PC handling based on BFD machine type.
- `sim_write()`/`sim_read()` bridge ELF/program loading and debugger memory access into the simulator’s split flash/SRAM model.

Risks:
- `flash` and `sram` are file-static globals, not per-CPU/per-instance; the file even notes flash/SRAM “should be moved to SIM_CPU”. That is a real reentrancy/multi-instance risk.
- `sim_open()` clears those globals unconditionally, so opening/resetting one instance affects all state in this translation unit.
- Some indirect SRAM accesses mask addresses with `SRAM_MASK`, but `OP_std_Y`, `OP_std_Z`, `OP_ldd_Y`, and `OP_ldd_Z` do not, so bounds behavior is inconsistent.
- `sim_write()` and `sim_read()` store `uint64_t size` into `int osize`, which can truncate large transfers.
- `avr_pc_set()` stores the incoming `sim_cia` directly, while register-store logic converts GDB’s PC representation from byte to word address; callers must supply the expected internal PC format.

Study notes:
- The interpreter is built around lazy predecode: unknown instructions are decoded on first execution or when skip-length logic needs the next instruction size.
- The register file lives inside `sram[0..31]`; SREG/SP and other special registers are just memory-mapped bytes in the same array.
- EXIT/ABORT are modeled as writes to fixed ports rather than a full device model, which makes this backend suitable for test-style bare-metal execution.
