# Research: sources/bpf-next/tools/testing/selftests/x86/ldt_gdt.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/ldt_gdt.c`
- Purpose: validates user-visible LDT/GDT descriptor installation, attribute decoding, invalidation, inheritance across fork/exec, size limits, and cross-CPU invalidation races.
- Important symbols/config: AR bit macros; `install_valid*()`, `install_invalid()`, `check_valid_segment()`, `check_invalid_segment()` using `lsl`/`lar`; `safe_modify_ldt()`, `test_gdt_invalidation()`.
- Dependencies: `modify_ldt`, optional `set_thread_area`, futex/pthreads for cross-CPU race test, `arch_prctl` on x86_64.
- Integration role: exercises old but still supported x86 segmentation ABIs and kernel housekeeping around descriptor lifetime and selector invalidation.
- Risks: mixes 32-bit-only and 64-bit-conditioned paths; several behaviors are kernel-version dependent; cross-CPU invalidation test is race-sensitive by design.
- Study notes: the exec test specifically checks that LDT state does not survive `execve`, while GDT invalidation probes hidden-base clearing for FS/GS.
