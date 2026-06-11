# Research: sources/bpf-next/arch/parisc/kernel/jump_label.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/jump_label.c`
- Purpose: PA-RISC static key backend that patches a site between `nop` and a short conditional-free branch.
- Important symbols/config: `reassemble_17()` encodes PA branch displacement fields; `arch_jump_label_transform()` emits either `INSN_NOP` or a `b,n` instruction (`0xe8000002 | ...`) using a 17-bit displacement from `jump_entry_code()` to `jump_entry_target()`.
- Dependencies: uses generic jump-label metadata and low-level `patch_text()` from text patching support.
- Integration role: enables runtime static-key toggling without full tracing/ftrace machinery.
- Risks/study notes: the branch reach is limited to 17-bit displacement after instruction-size adjustment (`distance -= 8`); overflow is fatal via `BUG_ON`; comment notes a wider-branch alternative could exist on 64-bit CPUs but is not implemented here.
