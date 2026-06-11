# Research: sources/binutils-gdb/gdb/syscalls/bfin-linux.xml

Source group: `group-000361-dc6da00e4d32`
Grouped report: `Docs/researches/groups/group-000361-dc6da00e4d32_research.md`

## `sources/binutils-gdb/gdb/syscalls/bfin-linux.xml`
- Purpose: generated Blackfin Linux syscall table with GDB group annotations.
- Important data: provenance is an explicit `gawk` extraction over `/usr/src/linux/arch/blackfin/include/asm/unistd.h`, which suggests this target’s source data was scraped more directly than the table-based architectures. Coverage ends much earlier than the mainstream arch files here, reaching `prlimit64=373`.
- Dependencies/integration: integrates the raw extracted syscall names/numbers with the same default-grouping pipeline used elsewhere. It includes Blackfin-specific entries like `bfin_spinlock`, `sram_alloc`, `sram_free`, and `dma_memcpy`, reflecting arch-local ABI surface.
- Risks/study notes: Blackfin is atypical and more frozen-looking; missing newer syscalls relative to AArch64/AMD64/ARM may reflect kernel support reality rather than stale generation alone. Because the source comment is a shell one-liner, reproduction depends on local kernel headers and exact extraction conventions.
