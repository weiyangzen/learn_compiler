# Research: sources/binutils-gdb/gdb/m32r-linux-nat.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/m32r-linux-nat.c`
- Purpose: native GNU/Linux M32R register access layer for live inferiors; plugs an `m32r_linux_nat_target` into `linux_nat_target`.
- Important symbols: `m32r_linux_nat_target::fetch_registers`, `store_registers`, `supply_gregset`, `fill_gregset`, `fetch_regs`, `store_regs`, `regmap`, `M32R_LINUX_NUM_REGS`.
- Register handling: native mode drops `EVB` by setting register count to `M32R_NUM_REGS - 1`; `PSW` and `CBR` are synthesized from split kernel fields; stack pointer comes from `SPU` vs `SPI` depending on a `psw` bit.
- Dependencies: ptrace (`PTRACE_GETREGS`/`SETREGS`), `regcache`, `linux-nat`, `inf-ptrace`, `m32r-tdep.h`, gregset ABI types.
- Integration role: live-process companion to the M32R target description; `INIT_GDB_FILE` assigns `linux_target` and registers the inferior child target.
- Risks: ptrace buffer is cast through `(int) &regs`, which is ABI-fragile on wider host pointer models; `fill_gregset` intentionally skips synthetic regs (`CBR`, `PSW`, `SPU`, `SPI`), so correctness depends on kernel layout and PSW decoding.
- Study notes: compare `regmap`/special-case logic here with core-file regset logic in `m32r-linux-tdep.c`; SP/PSW translation is the main architecture-specific detail.
