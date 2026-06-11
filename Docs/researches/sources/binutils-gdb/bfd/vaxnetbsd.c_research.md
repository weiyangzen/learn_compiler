# Research: sources/binutils-gdb/bfd/vaxnetbsd.c

Source group: `group-000150-3cbcc062b091`
Grouped report: `Docs/researches/groups/group-000150-3cbcc062b091_research.md`

## `sources/binutils-gdb/bfd/vaxnetbsd.c`
- Purpose: macro-only configuration shim for a NetBSD/VAX a.out-style backend with 4 KB page size.
- Important configuration: `TARGET_PAGE_SIZE 0x1000`, `SEGMENT_SIZE TARGET_PAGE_SIZE`, `DEFAULT_ARCH bfd_arch_vax`, `DEFAULT_MID M_VAX4K_NETBSD`, `TARGETNAME "a.out-vax-netbsd"`, `MY(OP) CONCAT2 (vax_aout_nbsd_,OP)`.
- Dependencies: same shared `netbsd.h` template model as `vax1knetbsd.c`; also sets `BYTES_IN_WORD 4` and clears `TARGET_IS_BIG_ENDIAN_P`.
- Integration role: defines a distinct BFD target name and machine/page-size profile for another NetBSD/VAX binary variant.
- Risks: same template-driven risk profile as the 1 KB file; page size and `DEFAULT_MID` are the substantive ABI-sensitive differentiators.
- Study notes: this file is best studied alongside `vax1knetbsd.c`; the contrast shows the template parameters likely governing segment/page layout in generated backend code.
