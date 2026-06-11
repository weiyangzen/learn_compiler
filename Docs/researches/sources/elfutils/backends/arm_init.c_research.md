# Research: sources/elfutils/backends/arm_init.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/arm_init.c`
Purpose: registers ARM backend hooks for relocations, segment/section naming, machine flags, register/core-note/auxv support, object attributes, return-value ABI, ABI CFI, relocation target typing, symbol type naming, data markers, machine-flag naming, and live/sample register support. It also sets frame/perf metadata and masks off THUMB bit in function addresses.

Dependencies: `common-reloc.c`, `libebl_PERF_FLAGS.h`, and all ARM hook implementations. Integration role: main ARM backend assembly point.

Risks/study notes: `func_addr_mask = ~(GElf_Addr)1` is critical for THUMB-aware symbol/address handling. Hook coverage is relatively broad, so edits here can affect readelf, unwinding, and validation at once.
