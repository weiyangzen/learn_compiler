# Research: sources/bpf-next/arch/loongarch/include/asm/module.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/module.h`
- Purpose/keys: module-loader arch metadata for GOT/PLT/PLT-index sections, ORC unwind payload, and ftrace trampolines; includes emitters like `emit_got_entry()` and `emit_plt_entry()` plus lookup helpers.
- Deps/role: relies on ELF section headers and LoongArch instruction encoders from `asm/inst.h`; used by module relocation code to synthesize indirect call stubs and unwind metadata.
- Risks/notes: PLT emission is width-dependent and relocation-immediate packing must match ISA encoding exactly; duplicate lookup is linear and assumes section bookkeeping is consistent.
