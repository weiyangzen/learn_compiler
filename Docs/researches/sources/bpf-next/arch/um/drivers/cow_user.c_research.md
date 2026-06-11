# Research: sources/bpf-next/arch/um/drivers/cow_user.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/cow_user.c`
Purpose: COW file format implementation for UML block devices. It defines header layouts for versions 1/2/3, computes bitmap/data offsets, writes new headers, reads old/broken headers, and initializes sparse COW files.

Important symbols/configuration: `struct cow_header_v1/v2/v3/v3_broken`; `COW_MAGIC`, `COW_VERSION`; `cow_sizes()`; `absolutize()` for storing absolute backing paths; `read_cow_header()` detects native/big-endian and the historic broken 64-bit V3 layout; `init_cow_file()` writes the header and extends the file to the data end.

Dependencies/integration: called by `ubd_kern.c`; uses the `kernel_strrchr` name directly because arch Makefile remaps `strrchr`.

Risks/study notes: path handling mutates the input string temporarily and uses `chdir`, so this code assumes controlled helper-thread context. V3 broken-layout recovery is intentionally bug-compatible; that is crucial when handling historical images. Alignment zero is detected but only logged, not always turned into a hard failure.
