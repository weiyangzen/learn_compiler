# Research: sources/bpf-next/arch/powerpc/kernel/optprobes_head.S

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/optprobes_head.S`
- Purpose: assembly template for optprobe detour buffers plus a statically reserved executable slot area.
- Important symbols/config: `optinsn_slot` reserve, `optprobe_template_entry`, `optprobe_template_op_address`, `optprobe_template_call_handler`, `optprobe_template_insn`, `optprobe_template_call_emulate`, `optprobe_template_ret`, `optprobe_template_end`. `CONFIG_PPC64` changes register save/restore and immediate-load placeholder length.
- Dependencies: stack frame macros, PACA TOC loading on PPC64, ABI-specific save/restore helpers.
- Integration role: provides the exact instruction sequence copied and patched by `optprobes.c` into live trampolines.
- Risks: any layout change affects hardcoded `TMPL_*` offsets in C; slot area must stay within branch reach of optimized probe sites.
- Study notes: the template builds a synthetic `pt_regs`, calls `optimized_callback`, emulates the trapped instruction, restores machine state, then branches back to the computed post-emulation NIP.
