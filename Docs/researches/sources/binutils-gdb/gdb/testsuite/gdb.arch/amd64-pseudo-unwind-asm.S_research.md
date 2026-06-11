# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-pseudo-unwind-asm.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-pseudo-unwind-asm.S`
Assembly test for pseudo-register unwinding of callee-saved `%rbx`. `callee` uses normal CFI, saves caller `%rbx` on stack with `.cfi_offset rbx, -24`, loads a sentinel `0x2021...2627` into `%rbx`, and stops at `break_here_asm`; `caller` sets `%rbx` to `0x1011...1617`, calls `callee`, and returns that value in `%rax`. No libc dependency; integration role is to verify GDB reconstructs caller-visible pseudo register state during unwind. Study note: the sentinel constants are the observable oracle.
