# Research: sources/bpf-next/mm/process_vm_access.c

Source group: `group-004015-8134a4f3a0f8`
Grouped report: `Docs/researches/groups/group-004015-8134a4f3a0f8_research.md`

## `sources/bpf-next/mm/process_vm_access.c`
- Purpose: implementation of `process_vm_readv` and `process_vm_writev`, enabling cross-process bulk memory copy via iovecs.
- Important symbols/config: `process_vm_rw_pages()` performs per-page iterator copies; `process_vm_rw_single_vec()` pins remote pages with `pin_user_pages_remote()` and copies them; `process_vm_rw_core()` resolves the target task/mm and iterates remote iovecs; `process_vm_rw()` validates/imports user iovecs before dispatching to the core.
- Dependencies: ptrace-style permission checking via `mm_access(..., PTRACE_MODE_ATTACH_REALCREDS)`, GUP/pinning APIs, `iov_iter`, task/mm lifetime helpers, compat-iovec handling.
- Integration role: syscall boundary layer around remote page pinning and local iterator copy; it bridges VFS-style iovec parsing with mm/GUP mechanics.
- Risks/study notes: partial success is intentional; if some data copied before an error, the syscall returns bytes copied instead of the error. The code bounds temporary `struct page *` storage to at most two kmalloc pages for reliability. The `task` parameter in `process_vm_rw_single_vec()` is unused in this snippet, which is worth noting when tracing call flow.
