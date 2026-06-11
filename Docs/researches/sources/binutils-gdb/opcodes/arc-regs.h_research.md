# Research: sources/binutils-gdb/opcodes/arc-regs.h

Source group: `group-000537-0060e932cd29`
Grouped report: `Docs/researches/groups/group-000537-0060e932cd29_research.md`

## `sources/binutils-gdb/opcodes/arc-regs.h`
- Purpose: data-only catalog of ARC auxiliary registers, expressed as `DEF(addr, cpu_mask, subclass, name)` entries. It is intended to be included with different `DEF` definitions; in the visible use, `arc-opc.c` turns it into `arc_aux_regs[]`.
- Important symbols/configuration: the register space is keyed by numeric address plus architecture/subclass constraints such as `ARC_OPCODE_ARCV1`, `ARC_OPCODE_ARC700`, `ARC_OPCODE_ARCv2EM`, `ARC_OPCODE_ARCv2HS`, `ARC_OPCODE_ARCFPX`, and feature subclasses like `DPX`/`DPA`. The same numeric address often appears multiple times with different CPU filters and names.
- Dependencies: relies on an external `DEF` macro contract and architecture/subclass constants from ARC opcode headers. By itself it provides no types or functions.
- Integration role: supplies name/address lookup data for auxiliary-register-aware assembly/disassembly. Because entries preserve CPU specificity, tooling can choose the correct symbolic name for a given architecture instead of treating aux register numbers as raw immediates.
- Risks: duplicate addresses are common and intentional, so consumers must filter by CPU/subclass correctly. Because the file is macro-expanded data, mistakes in include context or `DEF` shape can produce subtle table bugs rather than local compile errors.
- Study notes: treat this as a registry, not executable logic. The most useful way to read it is by address collisions and CPU gating, since those reveal where the same aux register slot changes meaning across ARC generations.
