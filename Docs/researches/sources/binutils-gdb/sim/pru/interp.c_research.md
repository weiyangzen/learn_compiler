# Research: sources/binutils-gdb/sim/pru/interp.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/pru/interp.c`
- Purpose: core TI PRU simulator runtime. It initializes CPU state, maps simulator register/PC callbacks, executes one instruction at a time, handles PRU-specific transfers (`XIN`/`XOUT`/`XCHG`), syscall emulation, loop hardware semantics, and standalone memory-region setup.
- Important symbols/config: `abort_on_dmem_zero_access`; endian helpers `pru_extract_unsigned_integer`/`pru_store_unsigned_integer`; subregister helpers `extract_regval`/`write_regval`; IMEM/ELF address translators; `pru_reg2dmem` and `pru_dmem2reg`; `set_initial_gprs`; `sim_step_once`; `sim_open`; `sim_create_inferior`; PRU option `error-null-deref`.
- Dependencies/integration: relies on `pru.h` macros/state layout, opcode decode via `pru_find_opcode` and generated `pru.isa`, and generic GNU sim services (`sim_core_*`, `sim_engine_halt`, `sim_parse_args`, `sim_syscall`, event ticking). It is the architecture entrypoint used by both standalone `run` and GDB `target sim`.
- Risks/study notes: address-space behavior is partly synthetic (`PC_ADDR_SPACE_MARKER` splits IMEM/DMEM for ELF/GDB); memory checks differ between standalone and GDB mode; `r30/r31` are forcibly zeroed after every step as I/O-only registers; MAC mode side effects happen on `XOUT` and/or every cycle depending on mode; cycle model is intentionally approximate except fixed penalties for `LBBO/SBBO/LBCO/SBCO`.
