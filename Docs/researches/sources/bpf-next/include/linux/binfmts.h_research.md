# Research: sources/bpf-next/include/linux/binfmts.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/binfmts.h`
- Purpose: core executable-format loading API and `execve` state container.
- Important symbols: `struct linux_binprm` holds the mutable state of an exec load, including argv/env staging, files, creds, flags, stack limit, and first bytes buffer; `struct linux_binfmt` defines loader and optional coredump callbacks; registration helpers `register_binfmt`/`insert_binfmt`; exec helpers like `begin_new_exec`, `setup_new_exec`, `finalize_exec`, `setup_arg_pages`, `bprm_change_interp`, `kernel_execve`.
- Dependencies: scheduler, unistd, arch exec hooks, UAPI binfmt definitions, and optional `CONFIG_BINFMT_MISC`.
- Integration role: executable loaders (ELF, script, misc, etc.) plug into this interface, while the exec core passes around `linux_binprm` through credential, interpreter, and memory-setup stages.
- Risks: `linux_binprm` contains multiple privilege and point-of-no-return flags that govern security-sensitive transitions. Callers/loaders must respect `secureexec`, `unsafe`, `per_clear`, and arg-staging semantics. MMU vs !MMU layout differs materially.
- Study notes: the comments on `point_of_no_return`, `secureexec`, and `interp`/`filename` split are central for understanding exec-flow correctness and observable process identity.
