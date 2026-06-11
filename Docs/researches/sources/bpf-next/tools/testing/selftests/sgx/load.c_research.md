# Research: sources/bpf-next/tools/testing/selftests/sgx/load.c

Source group: `group-004667-dc6403455824`
Grouped report: `Docs/researches/groups/group-004667-dc6403455824_research.md`

## `sources/bpf-next/tools/testing/selftests/sgx/load.c`
Purpose: host-side enclave loader that opens `/dev/sgx_enclave`, maps the enclave ELF, constructs segment metadata, reserves aligned enclave address space, issues SGX create/add-page/init ioctls, and tears down resources. Important symbols: `encl_load()`, `encl_build()`, `encl_delete()`, `encl_get_entry()`, internal helpers `encl_ioc_create()` and `encl_ioc_add_pages()`. Dependencies/integration: consumes `struct encl` from `main.h`, ELF headers, SGX ioctl structs from kernel headers, and the segment conventions expected by `test_encl.elf`. Risks: assumes first PT_LOAD RW segment is TCS-backed, assumes page alignment math matches enclave layout, and uses a simple first-`SHT_STRTAB` lookup for symbol names, which is good enough for this test binary but not a general ELF parser. Study notes: the key split is load-time metadata construction vs build-time ioctl sequencing.
