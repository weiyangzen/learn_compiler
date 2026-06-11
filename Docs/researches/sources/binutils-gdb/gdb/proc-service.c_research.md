# Research: sources/binutils-gdb/gdb/proc-service.c

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/proc-service.c`
- Purpose: implements the `proc_service.h` API GDB exposes to thread-debugging libraries such as `libthread_db`.
- Address conversion helpers: `ps_addr_to_core_addr` and `core_addr_to_ps_addr` preserve sign extension according to `exec_bfd()`’s VMA policy, which matters when translating between GDB `CORE_ADDR` and `psaddr_t`.
- Memory/register service functions: `ps_pdread`/`ps_pdwrite` delegate to `ps_xfer_memory` with scoped inferior switching; `ps_lgetregs`/`ps_lsetregs` and FP variants bridge between target regcache and `prgregset_t`/`prfpregset_t` using `fill_*`/`supply_*` helpers.
- Symbol lookup: `ps_pglobal_lookup` ignores `OBJ` and simply does a minimal-symbol lookup in the inferior’s program space, returning `PS_NOSYM` on failure.
- Architecture integration: `get_ps_regcache` deliberately uses the inferior’s main architecture rather than per-thread architecture because `libthread_db` expects that register layout.
- Dependencies: inferior/thread/program-space management, target memory/register APIs, BFD VMA policy, regcache/gregset/fpregset conversion helpers, and the `gdb_proc_service.h` ABI.
- Risks/study notes: symbol lookup is intentionally approximate (`OBJ` ignored). Address-sign-extension behavior is subtle and ABI-sensitive. Register transfer correctness depends on the “main architecture” assumption holding for the target/thread-db combination.
