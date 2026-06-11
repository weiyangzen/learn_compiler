# Research: sources/bpf-next/scripts/markup_oops.pl

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/markup_oops.pl`
Consumes x86/x86_64 oops text on stdin, extracts fault address/register state, disassembles the relevant object with `objdump -dS`, and annotates nearby instructions with register values. Important symbols are `parse_x86_regs`, `process_x86_regs`, `InRange`, and the module-path/vma-offset logic; it depends on `modinfo`, `objdump`, `uname`, and optionally `--cross-compile`, and is tightly coupled to legacy x86 oops formatting, so regex drift or atypical disassembly formats are the main failure mode.
