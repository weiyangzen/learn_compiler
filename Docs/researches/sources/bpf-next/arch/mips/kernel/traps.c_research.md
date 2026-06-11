# Research: sources/bpf-next/arch/mips/kernel/traps.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/traps.c`
- Purpose: main MIPS exception/trap subsystem, covering vector installation, register dumps, reserved-instruction emulation, FPU/MSA fault handling, bus/cache/parity errors, watchpoints, NMI/EJTAG, and per-CPU trap setup.
- Important symbols: reporting helpers (`show_*`, `die()`, `show_registers()`), emulators (`simulate_llsc`, `simulate_rdhwr_*`, `simulate_sync`, `simulate_fp`, `simulate_loongson3_cpucfg`), handlers (`do_be`, `do_ri`, `do_cpu`, `do_fpe`, `do_msa`, `do_bp`, `do_tr`, `do_watch`, `do_mcheck`, `do_reserved`), vector installers (`set_except_vector`, `set_vi_handler`, `set_handler`, `trap_init`, `per_cpu_trap_init`), and board hooks like `board_be_init`, `board_ebase_setup`.
- Configuration/platform behavior: extensive gating by FP/MSA support, microMIPS, VEIC/VINT/DIVEC, Loongson emulation, parity options, CPU PM restore, and ISA revision features. `trap_init()` assembles the runtime exception table based on available CPU features.
- Dependencies/integration: sits at the center of low-level exception entry assembly, MM/TLB setup, notifier chains (`cu2_chain`, `nmi_chain`), perf emulation-fault accounting, FPU emulator, SMP/CPU IDs, and board-specific vector/custom-error handlers.
- Risks: highest-complexity file in this set. It mixes architectural emulation, fatal exception policy, vector memory patching, and hardware errata workarounds. Small mistakes can crash before console or scheduler are reliable. Several paths intentionally jump between user/kernel fault models and must restore EPC/RA carefully.
- Study notes: read in layers: diagnostics/reporting, instruction emulation, individual exception handlers, then boot-time vector setup. It is the key file for understanding how MIPS Linux turns raw exception causes into signals, emulation, or panics.
