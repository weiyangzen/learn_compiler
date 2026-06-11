# Research: sources/bpf-next/arch/powerpc/include/asm/exception-64s.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/exception-64s.h`
Purpose: low-level Book3S 64-bit exception-return and speculation-flush macro definitions for native and iSeries/pSeries paths. It encodes PACA save offsets and return-site annotations.
Key symbols/config: `EX_SIZE`, `EX_*` save offsets, `STF_*_BARRIER_SLOT`, `ENTRY_FLUSH_SLOT`, `INTERRUPT_TO_KERNEL`, `RFI_TO_*`, `HRFI_TO_*`, `RFSCV_TO_USER`, `do_uaccess_flush()`.
Integration/risk/study: This is mitigation-heavy assembly support; return macros deliberately include nop slots for runtime patching of flush/barrier sequences. Study it with the associated fixup machinery.
