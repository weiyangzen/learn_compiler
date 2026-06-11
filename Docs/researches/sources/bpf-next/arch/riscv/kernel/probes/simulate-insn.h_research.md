# Research: sources/bpf-next/arch/riscv/kernel/probes/simulate-insn.h

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/simulate-insn.h`
Header for probe instruction simulation. It declares the simulation entry points and defines two decode-time macros: `RISCV_INSN_REJECTED` to reject unsupported instructions and `RISCV_INSN_SET_SIMULATE` to bind `api->handler = simulate_<name>` and return `INSN_GOOD_NO_SLOT`.

Dependencies are `asm/insn.h` for instruction classifiers like `riscv_insn_is_*`. Integration role is glue between decode logic and runtime handlers in `simulate-insn.c`. Risk is macro coupling: callers must provide `api` and return enum constants matching this header’s assumptions.
