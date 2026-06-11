# Research: sources/bpf-next/arch/um/os-Linux/skas/process.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/skas/process.c`
Purpose: host-side lifecycle for UML userspace processes, trap/syscall handling loop, bootstrapping of the embedded stub executable, and thread-switching/jump-buffer control. Important symbols: `start_userspace()`, `userspace()`, `wait_stub_done[_seccomp]()`, `handle_trap()`, `init_stub_exe_fd()`, `new_thread()`, `switch_threads()`, `start_idle_thread()`, `halt_skas()`, `reboot_skas()`. Dependencies: almost every major UML subsystem: ptrace/seccomp startup, stub data ABI, time-travel, signal handlers, register marshalling, tempdir/memfd support, and current-mm turnstiles. Integration role: this is the host/runtime heart of skas mode, moving execution back and forth between the guest kernel thread and host userspace child. Risks/study notes: highest-risk area; ptrace and seccomp paths differ materially, seccomp child/stub death handling is tricky, and jump-buffer reboot/halt logic is nonstandard control flow.
