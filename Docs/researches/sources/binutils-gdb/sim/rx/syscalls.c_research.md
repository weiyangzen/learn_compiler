# Research: sources/binutils-gdb/sim/rx/syscalls.c

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/rx/syscalls.c`
Purpose: implements RX simulator host/syscall bridge, mostly for newlib-style semihosted calls via `int #255`.

Important symbols/configuration:
- Callback indirection: static `callbacks`, `set_callbacks`, `get_callbacks`.
- Argument decoding state: globals `argp`, `stackp`; `arg()` fetches from `R1..R4` then stack.
- Target memory marshaling: `read_target`, `write_target`.
- `rx_syscall(int id)` dispatches supported syscall IDs and writes return values into `R1`.

Dependencies:
- `sim/callback.h` host callback ABI.
- `cpu.h`/`mem.h` for registers and target memory access.
- `target-newlib-syscall.h` for syscall number constants.
- Uses `trace`, `verbose`, `heaptop`, `heapbottom`, `rx_cycles`, `mem_usage_cycles()` from elsewhere.

Integration role:
- Called from `RXO_int` handler in `rx.c` when interrupt vector `255` is used.
- Supports both callback-backed host I/O and direct host libc fallbacks for some operations.
- Maintains heap watermark state for stack/heap collision reporting in `reg.c`.

Risks:
- Fixed 256-byte transfer buffer truncates oversized `read`/`write` requests per call.
- Mixed use of raw numeric cases (`11`, `255`) and symbolic constants reduces clarity.
- Global `argp`/`stackp` makes nested/reentrant syscall dispatch unsafe.
- Host file access is intentionally exposed; behavior differs depending on `callbacks` presence.

Study notes:
- `open` is unusual: it skips to stack arguments because newlib’s variadic ABI leaves `r3/r4` unused here.
- `case 11` is effectively `sbrk` heap-top tracking, not a full allocator.
- `kill` treats pid `42` as the simulated process.
