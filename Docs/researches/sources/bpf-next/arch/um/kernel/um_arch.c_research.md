# Research: sources/bpf-next/arch/um/kernel/um_arch.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/um_arch.c`
Purpose: main UML architecture boot/setup file, command-line parsing, host capability discovery, memory-layout sizing, panic handling, suspend hooks, and placeholder text-patching hooks. Important symbols: `linux_main()`, `setup_arch()`, `uml_finishsetup()`, `add_arg()`, `uml_checksetup()`, `panic_exit()`, globals like `uml_physmem`, `physmem_size`, `stub_start`, `task_size`, `start_vm/end_vm`. Dependencies: early host checks, DTB/initrd hooks, Kbuild-generated setup tables (`__uml_setup_*`), SMP possible-map fill, random seeding, and skas startup. Integration role: computes the entire UML virtual/physical layout and dispatches into the runtime established by other arch/um files. Risks/study notes: memory sizing around host top address, stub reservation, exec-shield gap, and `TASK_SIZE` alignment is fundamental ABI/layout logic; text-patching functions are stubs because UML does not support those x86 live-patching paths.
