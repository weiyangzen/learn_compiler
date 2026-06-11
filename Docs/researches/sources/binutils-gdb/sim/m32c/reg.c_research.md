# Research: sources/binutils-gdb/sim/m32c/reg.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/reg.c`
Central register/flag implementation and a large share of simulator global state. It defines globals like `regs`, `m32c_cpu`, `decode_opcode`, masks, heap/stack trackers, trace knobs, and implements CPU-family selection, register banking, composite register access (`r2r0`, `a1a0`, etc.), condition evaluation, flag-update helpers, and trace/dump output. Integration role is foundational because all execution, memory, interrupt, and syscall code reads or mutates this state. Risks: heavy reliance on globals makes the simulator non-reentrant; stack/heap collision handling exits the process directly; flag logic is architecture-width-sensitive and worth checking first when arithmetic instructions misbehave.
