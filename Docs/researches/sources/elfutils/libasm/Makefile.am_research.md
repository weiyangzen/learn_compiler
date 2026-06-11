# Research: sources/elfutils/libasm/Makefile.am

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libasm/Makefile.am`
Purpose: Automake recipe for building `libasm` static, PIC, and shared artifacts plus headers and export map. Important configuration: `VERSION = 1`, `libasm_a_SOURCES`, shared-library link recipe using `libasm.map`, conditional `-lpthread` under `USE_LOCKS`, and manifest generation. Dependencies: `../lib/libeu.a`, `libebl`, `libelf`, `libdw`, `config/eu.am`. Integration role: defines how assembler/disassembler sources become `libasm.so` with symbol versioning and the installed public header. Risks/study notes: shared build depends on whole-archive linking of the PIC archive; export control comes from `libasm.map`, so that file is ABI-critical.
