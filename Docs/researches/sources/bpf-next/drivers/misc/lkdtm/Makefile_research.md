# Research: sources/bpf-next/drivers/misc/lkdtm/Makefile

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/Makefile`
- Purpose: build composition for LKDTM (Linux Kernel Dump Test Module) crash/invariant tests.
- Important symbols/configuration:
  - Aggregates `core.o`, `bugs.o`, `heap.o`, `perms.o`, `refcount.o`, `rodata_objcopy.o`, `usercopy.o`, `kstack_erase.o`, `cfi.o`, `fortify.o`, plus `powerpc.o` conditionally.
  - Special objcopy rule renames `.noinstr.text` to `.rodata` for `rodata_objcopy.o`.
  - Removes LTO/rethunk/CFI flags from the rodata test object.
- Dependencies/integration:
  - Driven by `CONFIG_LKDTM`; some subtests depend on architecture/config-specific protections.
- Risks:
  - Build flags are part of the test semantics; changing them can invalidate what a given LKDTM test is trying to prove.
- Study notes:
  - This Makefile is not passive: the custom objcopy target is itself part of the test harness.
