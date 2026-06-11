# Research: sources/binutils-gdb/sim/bfin/linux-fixed-code.s

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/linux-fixed-code.s`
- Purpose: assembly source for the Blackfin Linux fixed-code userspace ABI region.
- Important symbols: `_sigreturn_stub`, `_atomic_xchg32`, `_atomic_cas32`, `_atomic_add32`, `_atomic_sub32`, `_atomic_ior32`, `_atomic_and32`, `_atomic_xor32`, and `_safe_user_instruction`.
- Dependencies: Blackfin assembler syntax and the generation rule in `local.mk`, which converts the assembled object into `linux-fixed-code.h`.
- Integration role: provides known-entry helper routines expected by Linux userspace ABI conventions; the simulator injects the resulting bytes into a fixed address range.
- Risks: the “atomic” helpers are straight load/compute/store sequences with no lock/retry semantics in this source; any ABI consumer depends on exact layout/alignment from the `.align 16` blocks.
- Study notes: `_sigreturn_stub` issues `EXCPT 0` with syscall number `173`, matching the syscall table’s `rt_sigreturn`.
