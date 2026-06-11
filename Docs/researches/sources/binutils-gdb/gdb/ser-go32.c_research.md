# Research: sources/binutils-gdb/gdb/ser-go32.c

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/ser-go32.c`
Purpose: DOS/GO32 serial backend for hardwired UARTs, using direct port I/O and DPMI interrupt handlers.

Important symbols: extensive NS16550 register/bit definitions; `dos_ttystate` models per-port hardware/software state including circular RX buffer and error counters; `dos_comisr` is the interrupt service routine; `dos_hookirq/dos_unhookirq` install DPMI handlers; `dos_open/close/readchar/write/setbaudrate/setstopbits/sendbreak` implement the backend; `dos_ops` registers the `"hardwire"` interface; `INIT_GDB_FILE` installs the backend plus `set/show com[1-4]{base,irq}` and `info serial`.

Dependencies: DOS headers (`dos.h`, `go32.h`, `dpmi.h`), direct I/O functions, GDB CLI command registration, the shared `serial_ops` framework.

Integration role: platform-specific transport for legacy DOS-hosted GDB builds, bypassing Unix/Win32 APIs entirely.

Risks: heavy reliance on direct hardware access, global mutable port/interrupt tables, busy waits, and invented pseudo-fd values; comments explicitly call the fd invention a “Bad Idea”; interrupt and buffer correctness are timing-sensitive.

Study notes: mostly historically important. Useful if studying how serial backends can diverge radically while still fitting `serial_ops`.
