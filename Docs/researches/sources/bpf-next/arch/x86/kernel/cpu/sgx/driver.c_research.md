# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/driver.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/driver.c`
- Purpose: `/dev/sgx_enclave` misc-device front end: open/release/mmap/ioctl plumbing and SGX capability-mask initialization.
- Important symbols: `sgx_open()`, `sgx_release()`, `sgx_mmap()`, `sgx_get_unmapped_area()`, `sgx_drv_init()`, globals `sgx_attributes_reserved_mask`, `sgx_xfrm_reserved_mask`, `sgx_misc_reserved_mask`.
- Dependencies/integration: allocates `sgx_encl`, registers mmu-notifier tracking through `sgx_encl_mm_add()`, dispatches to `sgx_ioctl()`, and uses `sgx_inc_usage_count()` to serialize `EUPDATESVN`.
- Risks/study notes: init hard-requires `SGX_LC` and `SGX1` for native device exposure; release path carefully drains lingering `mm_list` entries with SRCU/mmu-notifier ordering; mappings are shared-style only because `MAP_PRIVATE` is rejected.
