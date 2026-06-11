# Research: sources/bpf-next/kernel/audit.h

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/kernel/audit.h`
- Purpose: internal audit subsystem header defining `audit_context`, rule/list support types, watch/tree interfaces, and cross-file helper prototypes.
- Important symbols/config: `enum audit_state`, `struct audit_entry`, `struct audit_names`, `struct audit_stamp`, and especially `struct audit_context`, which stores syscall/io_uring audit state, collected paths, credentials, tree/watch references, and feature-specific unions (IPC, MQ, capset, mmap, openat2, execve, module, time). `AUDIT_NAMES` fixes the count of preallocated path slots.
- Dependencies: kernel fs/audit/security/skbuff/tty headers plus UAPI types like `mqd_t` and `struct open_how`. `CONFIG_AUDITSYSCALL` toggles many rule/tree/watch helpers between real declarations and inert stubs.
- Integration role: shared contract between `audit.c`, `auditfilter.c`, watch/tree/fsnotify helpers, and syscall auditing code not shown here. The context layout is central to how audit state survives across syscall entry/exit.
- Risks: the header exposes many lifetime-sensitive pointers and list anchors; much of the discipline is external. The large anonymous union means field validity is type-dependent and easy to misuse if call sites disagree on `context->type`.
- Study notes: `audit_context` is the struct to map before reading other files. The stubbed-out `CONFIG_AUDITSYSCALL` alternatives also show which features are optional rather than core.
