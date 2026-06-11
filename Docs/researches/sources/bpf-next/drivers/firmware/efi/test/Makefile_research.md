# Research: sources/bpf-next/drivers/firmware/efi/test/Makefile

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/efi/test/Makefile`
Build role: compiles `efi_test.o` when `CONFIG_EFI_TEST` is enabled. It is a simple Kbuild leaf for the EFI runtime test driver. Study note: there are no extra objects or conditional helpers here, so functionality lives entirely in `efi_test.c`/`efi_test.h`.
