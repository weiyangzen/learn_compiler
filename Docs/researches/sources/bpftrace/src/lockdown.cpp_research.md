# Research: sources/bpftrace/src/lockdown.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/lockdown.cpp`
- Purpose: detects Linux kernel lockdown state and emits a user-facing warning for incompatible confidentiality mode.
- Important symbols: `read_security_lockdown()` parses `/sys/kernel/security/lockdown`; `emit_warning()` prints INSTALL.md guidance.
- Dependencies: standard file I/O only; several included sys headers are unused in the visible implementation.
- Integration role: startup gate in `main.cpp` before attempting privileged BPF operations.
- Risks: parser assumes bracketed field tokens are non-empty and formatted as expected; unsupported/missing sysfs file degrades to `Unknown`.
- Study notes: only confidentiality mode is treated as fatal by the caller; integrity mode is detectable but not blocked here.
