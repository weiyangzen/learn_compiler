# Research: sources/elfutils/backends/x86_64_init.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/x86_64_init.c`
- Purpose: Registers x86-64/x32 backend hooks.
- Key symbols: `x86_64_init` installs relocation, section-type, core-note, return-value, register-info, auxv, disassembly, ABI CFI, live-register, sample-register, unwind, and relocation-target hooks. It sets `frame_nregs = 17`, `perf_frame_regs_mask = PERF_FRAME_REGISTERS_X86_64`, and primes cached perf mapping with `__libebl_init_cached_regs_mapping`.
- Dependencies/integration/risks: Central glue tying together multiple backend source files and performance-sample support. Recent copyright years suggest active maintenance. Risk is backend-class multiplexing: `ELFCLASS32` under the x86-64 machine routes to x32-specific core-note handling but keeps the broader x86-64 hook set.
