# Research: sources/binutils-gdb/gdbserver/linux-sparc-low.cc

Source group: `group-000408-15fd13277b37`
Grouped report: `Docs/researches/groups/group-000408-15fd13277b37_research.md`

## `sources/binutils-gdb/gdbserver/linux-sparc-low.cc`
- Purpose: SPARC64 Linux backend for `gdbserver`, handling register-set packing/unpacking, stack-window register recovery, software breakpoints, and target-description setup.
- Important symbols/config:
  - `sparc_regmap` describes register offsets in ptrace regset buffers; locals/ins (`l0..i7`) are marked `-1` because they live in the stack frame rather than the primary GPR regset.
  - `gregs_ranges[]` and `fpregs_ranges[]` define which logical registers belong to general vs FP regsets.
  - `BIAS = 2047` is the SPARC64 stack-bias constant used when loading/storing windowed registers from memory.
  - `sparc_breakpoint` is a 4-byte trap instruction.
- Dependencies/integration:
  - Uses `linux-low.h`, `nat/gdb_ptrace.h`, `gdb_proc_service.h`, optional `<sys/reg.h>`, and auto-generated `tdesc_sparc64`.
  - Relies on target memory access (`the_target->read_memory`/`write_memory`) to fetch/store register windows on the inferior stack.
- Integration role:
  - Unlike flat-register architectures, GPR regset marshalling is split: some registers come from ptrace regsets, others are reconstructed from the stack using the current SP plus bias.
  - Exposes two ptrace regsets: general and floating-point.
- Risks/study notes:
  - Correctness depends on the current stack frame being readable and matching SPARC register-window conventions.
  - `low_set_pc` is intentionally omitted; only `low_get_pc` is specialized here.
  - This file is a strong example of architecture backends that must combine regset I/O with live-memory reconstruction.
