# Research: sources/bpf-next/arch/powerpc/kernel/optprobes.c

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/optprobes.c`
- Purpose: PowerPC kprobe jump optimization backend, generating detour buffers and patching probe sites into direct branches.
- Important symbols/config: `can_optimize()`, `arch_prepare_optimized_kprobe()`, `optimized_callback()`, `arch_optimize_kprobes()`, `arch_unoptimize_kprobe()`. Template offsets (`TMPL_*_IDX`) tie this C file to `optprobes_head.S`.
- Dependencies: kprobes core, instruction analysis/emulation (`analyse_instr()`, `emulate_step`), branch construction helpers, text patching, per-arch template symbols from assembly.
- Integration role: decides whether a probed instruction can be safely emulated from a trampoline, allocates a nearby slot, patches in callback/emulation/return branches, then overwrites the original site with a branch to the slot.
- Risks: only kernel text is supported, not module text; branch distance must fit PowerPC relative-branch range both into and out of the detour buffer; template patching assumes exact assembly layout.
- Study notes: read together with `optprobes_head.S`; the C side mostly fills relocation-like holes in the assembly template.
