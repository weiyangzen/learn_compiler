# Research: sources/bpf-next/arch/parisc/math-emu/math-emu.h

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/math-emu.h`
- Purpose: tiny public interface for the parisc math-emulation trap handler.
- Key symbols/deps: includes `<asm/ptrace.h>` and declares `extern int handle_fpe(struct pt_regs *regs);`.
- Integration/risks/study notes: this is the bridge from trap code into the emulation subsystem; there is no implementation detail here, only the exported entrypoint contract.
