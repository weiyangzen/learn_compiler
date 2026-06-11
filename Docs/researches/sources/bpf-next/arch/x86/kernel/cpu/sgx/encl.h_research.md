# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/encl.h

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/encl.h`
- Purpose: software-defined enclave data structures and local helpers.
- Important symbols: `sgx_encl_page`, `sgx_encl_mm`, `sgx_encl`, `sgx_va_page`, `sgx_backing`, flags `SGX_ENCL_*`, and helper `sgx_encl_find()`.
- Dependencies/integration: this is the central shared contract between SGX fault handling, ioctl flows, and reclamation.
- Risks/study notes: `sgx_encl_page.desc` is overloaded with base address, VA slot offset, and reclaim flag; `vm_max_prot_bits` is the kernel’s build-time permission ceiling used by mmap/mprotect validation.
