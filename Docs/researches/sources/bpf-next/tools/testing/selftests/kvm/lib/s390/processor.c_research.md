# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/s390/processor.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/s390/processor.c`
- Purpose: s390 architecture backend for region/segment/page-table setup, vCPU state initialization, and guest argument/register plumbing.
- Key symbols: `virt_arch_pgd_alloc()`, `virt_alloc_region()`, `virt_arch_pg_map()`, `addr_arch_gva2gpa()`, `vm_arch_vcpu_add()`, `vcpu_arch_set_entry_point()`, `vcpu_args_set()`.
- Dependencies/integration: uses s390-specific page-table formats (`REGION_ENTRY_*`, `PAGE_INVALID`), KVM `kvm_regs`/`kvm_sregs`, and writes PSW fields directly through `vcpu->run`.
- Risks/study notes: assumes host/guest page size equals `PAGE_SIZE`; unsupported page sizes fail immediately. Unlike some other backends, `assert_on_unhandled_exception()` is empty, so tests rely on other exit-path validation.
