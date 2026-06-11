# Research: sources/bpf-next/arch/um/os-Linux/start_up.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/start_up.c`
Purpose: early host capability checks deciding between seccomp and ptrace userspace modes, plus host CPU feature parsing. Important symbols: `os_early_checks()`, `check_ptrace()`, `check_sysemu()`, `init_seccomp()`, `seccomp_helper()`, `get_host_cpu_features()`, `uml_seccomp_config`, global `using_seccomp`. Dependencies: fork/clone/ptrace/seccomp/BPF, stub state extraction, tmp-exec checks, and `init_pid_registers()`. Integration role: gates UML boot on host support and seeds baseline register/FPU state for later execution. Risks/study notes: failure modes are fatal very early; seccomp mode is preferred when available but explicitly documented as insecure for untrusted guest userspace.
