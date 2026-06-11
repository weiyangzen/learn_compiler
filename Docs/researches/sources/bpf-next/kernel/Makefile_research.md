# Research: sources/bpf-next/kernel/Makefile

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/kernel/Makefile`
- Purpose: top-level `kernel/` build manifest selecting core kernel objects/subdirectories and per-object instrumentation/sanitizer flags.
- Important symbols/config: `obj-y` establishes unconditional core objects and subdirs; many `obj-$(CONFIG_...)` lines gate features like audit, BPF, tracing, cgroups, KUnit tests, and crash/kexec support. Per-file overrides such as `KCOV_INSTRUMENT_softirq.o := n`, `KASAN_SANITIZE_kcov.o := n`, and `CFLAGS_kcov.o := ...` tune instrumentation safety. Custom rules generate `config_data.gz` and `kheaders_data.tar.xz`.
- Dependencies: uses Kbuild primitives like `if_changed`, `filechk`, `cmd_and_savecmd`, `FORCE`, generated-file dependencies, and `find`-based source/header list builders.
- Integration role: this file is what includes `audit.o`, `auditfilter.o`, and optionally `acct.o`; without the right `CONFIG_*` selections those compilation units do not enter the kernel build.
- Risks: instrumentation exclusions are policy, not syntax; changing them can cause recursion, performance collapse, or invalid noinstr/interrupt behavior. Generated-target rules for kheaders are sensitive to source/header list accuracy and symlink changes.
- Study notes: for this subset, note `obj-$(CONFIG_BSD_PROCESS_ACCT) += acct.o`, `obj-$(CONFIG_AUDIT) += audit.o auditfilter.o`, and `obj-$(CONFIG_AUDITSYSCALL) += auditsc.o audit_watch.o audit_fsnotify.o audit_tree.o`.
