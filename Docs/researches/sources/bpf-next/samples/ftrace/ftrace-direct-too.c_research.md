# Research: sources/bpf-next/samples/ftrace/ftrace-direct-too.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/ftrace/ftrace-direct-too.c`
- Purpose: direct ftrace sample for a multi-argument function, targeting `handle_mm_fault`.
- Key symbols: `my_direct_func(struct vm_area_struct *, unsigned long, unsigned int, struct pt_regs *)` mirrors the traced function’s argument registers; assembly trampolines save/restore argument registers before returning to the original control flow.
- Dependencies/integration: shows how direct ftrace can hook a function with richer calling convention requirements.
- Risks/study notes: this is the clearest example of why direct trampolines are arch- and prototype-specific; any register-save mismatch would corrupt the traced call.
