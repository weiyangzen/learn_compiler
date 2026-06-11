# Research: sources/bpf-next/arch/mips/boot/elf2ecoff.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/boot/elf2ecoff.c`
- Purpose: standalone host tool that converts a 32-bit ELF kernel image into stripped ECOFF for MIPS boot firmware that only understands ECOFF.
- Important symbols: `copy()` streams segment bytes; `combine()` merges contiguous text/data/bss ranges; `saveRead()` loads ELF header tables; `convert_*()` byte-swaps ELF/ECOFF structs when host endianness differs; `main()` validates loadable program headers, synthesizes ECOFF file/a.out/section headers, copies PT_LOAD segments, and appends 4 KiB PROM padding.
- Dependencies/integration: uses libc, `<elf.h>`, `<netinet/in.h>` for `ntohs()`, and local `ecoff.h` macros like `OMAGIC`, `N_TXTOFF`, `N_DATOFF`, `MIPSEBMAGIC`; sits in the MIPS boot image generation path.
- Risks/study notes: only supports simple contiguous PT_LOAD layouts; ignores symbols/relocs; aborts on unsupported program headers, large inter-segment gaps, or non-monotonic section ordering; endian handling is manual and only for 32-bit ELF/ECOFF structures.
