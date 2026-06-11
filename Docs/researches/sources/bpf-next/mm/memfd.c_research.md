# Research: sources/bpf-next/mm/memfd.c

Source group: `group-004006-b68de7ade546`
Grouped report: `Docs/researches/groups/group-004006-b68de7ade546_research.md`

## `sources/bpf-next/mm/memfd.c`
- Purpose: implements `memfd_create`, memfd sealing, seal enforcement for `mmap`, and folio allocation support for memfd pinning, shared between tmpfs-backed memfd and hugetlb-backed memfd.
- Important symbols/configuration:
  - Pin detection: `memfd_folio_has_extra_refs()`, `memfd_tag_pins()`, `memfd_wait_for_pins()`. Uses `MEMFD_TAG_PINNED` by reusing `PAGECACHE_TAG_TOWRITE`.
  - Allocation: `memfd_alloc_folio()` allocates from hugetlbfs or falls back to `shmem_read_folio()`.
  - Seals: `memfd_file_seals_ptr()`, `memfd_add_seals()`, `memfd_get_seals()`, `memfd_fcntl()`, `F_ALL_SEALS`.
  - Exec/noexec policy: `check_sysctl_memfd_noexec()`, `sanitize_flags()`, `memfd_check_seals_mmap()`, `check_write_seal()`.
  - File creation: `memfd_alloc_file()` and `SYSCALL_DEFINE2(memfd_create, ...)`.
- Dependencies/integration:
  - Tied to shmem and hugetlbfs inode-private seal storage, VFS inode locking, xarray page cache scanning, GUP/pinning (`memfd_alloc_folio()` is called from GUP side per comment), LSM init via `security_inode_init_security_anon()`, and pid-namespace sysctl policy for `vm.memfd_noexec`.
  - `memfd_create` returns anonymous files with standardized mode/flags and optional sealing/exec restrictions.
- Risks:
  - `F_SEAL_WRITE` relies on draining/waiting for extra folio refs; long-lived pins can force `-EBUSY`.
  - Tag reuse is deliberate but non-obvious; correctness depends on tmpfs/hugetlbfs never meaningfully using that tag.
  - `SEAL_EXEC` auto-implies stronger write/grow/shrink restrictions, so callers may get more seals than requested.
  - `sanitize_flags()` plus sysctl policy can silently add `MFD_EXEC`/`MFD_NOEXEC_SEAL` or reject userspace combinations.
- Study notes:
  - The important control flow is `memfd_create -> sanitize_flags -> alloc_name -> memfd_alloc_file`.
  - For sealing semantics, `memfd_add_seals()` and `memfd_check_seals_mmap()` are the main enforcement points.
  - Hugetlb memfd handling is explicit in both allocation and seal storage paths.
