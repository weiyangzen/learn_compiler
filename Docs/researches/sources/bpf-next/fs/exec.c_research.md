# Research: sources/bpf-next/fs/exec.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exec.c`
- Purpose: core `execve`/`execveat` implementation. It opens executable files, builds `linux_binprm`, copies argv/envp onto the new stack, chooses a binary format handler, switches `mm`, commits credentials, and finishes syscall entry points.
- Important symbols: `formats`/`binfmt_lock` manage registered `linux_binfmt` handlers; `bprm_mm_init()`, `bprm_stack_limits()`, `copy_strings()` and `setup_arg_pages()` build the initial userspace stack; `do_open_execat()` enforces `MAY_EXEC`, `noexec`, regular-file, and deny-write rules; `begin_new_exec()` is the point-of-no-return transition; `search_binary_handler()` iterates `fmt->load_binary`; `do_execveat_common()` and `kernel_execve()` are the public orchestration paths.
- MMU split matters: `CONFIG_MMU` uses a temporary stack VMA plus GUP-backed argument pages; non-MMU keeps argument pages in `bprm->page[]` and later copies them to the user stack with `transfer_args_to_stack()`.
- Security/credential flow: `prepare_bprm_creds()`, `check_unsafe_exec()`, `bprm_fill_uid()`, `bprm_creds_from_file()`, `would_dump()`, `security_bprm_*()` hooks, `commit_creds()`, dumpability decisions, and `cred_guard_mutex` sequencing are tightly ordered to avoid ptrace/FD/CLOEXEC races.
- Concurrency/process-state role: `de_thread()` collapses a thread group to one thread before exec; `exec_mmap()` swaps `tsk->mm` under `exec_update_lock`; `unshare_sighand()` and `unshare_files()` make shared state private before signal/file-table reset.
- Risks/study notes: this file is full of “must happen before/after” invariants. Error handling after `point_of_no_return` is intentionally fatal. Stack accounting, `argc==0` repair, interpreter chaining depth (`>5` => `-ELOOP`), and `AT_EXECVE_CHECK` short-circuiting are easy places for subtle regressions.
