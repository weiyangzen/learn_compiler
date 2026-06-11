# Research: sources/elfutils/backends/i386_init.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/i386_init.c`
Purpose: initializes the i386 backend with relocation handling, GOTPC checks, core-note parsing, debug-section filtering override, return-value ABI, register info, auxv, disassembly, ABI CFI, live/sample register support, perf register mapping, and unwind hooks. It sets `frame_nregs = 9`.

Dependencies: `common-reloc.c`, `libebl_PERF_FLAGS.h`, and various x86 helpers. Integration role: central registration point for i386 backend behavior.

Risks/study notes: the comment notes GCC’s higher DWARF register count but intentionally limits unwind core regs to 9. `generic_debugscn_p = eh->debugscn_p;` captures prior behavior before overriding, which is an integration subtlety.
