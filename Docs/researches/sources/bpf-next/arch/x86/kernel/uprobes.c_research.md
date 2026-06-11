# Research: sources/bpf-next/arch/x86/kernel/uprobes.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/uprobes.c`
Purpose: x86-specific user-space probe support, including instruction validation, out-of-line execution, optimized trampoline-based patching, and uretprobe/syscall trampolines.

- Important symbols: opcode allowlists `good_insns_*`, `uprobe_init_insn()`, `arch_uprobe_analyze_insn()`, RIP-relative rewrite helpers, XOL ops tables, optimized patching helpers `int3_update()` / `swbp_optimize()`, syscalls `uprobe` and `uretprobe`.
- Instruction analysis: decodes candidate instructions, rejects unsafe prefixes/system instructions, recognizes branch/push instructions for software emulation, and annotates fixups like `UPROBE_FIX_IP`, `UPROBE_FIX_CALL`, and RIP-scratch-register handling.
- XOL path: `arch_uprobe_pre_xol()` arms single-step and redirects `ip` to copied instruction; `arch_uprobe_post_xol()` restores trap state, adjusts `ip/sp`, and optionally synthesizes `SIGTRAP`.
- Optimization path: on x86-64, NOP-sized probes can be replaced with `call` to a per-mm executable trampoline page using multi-step INT3-assisted text patching to avoid `stop_machine()`.
- Dependencies: x86 decoder/effective-address helpers, `uprobes` core callbacks, shadow stack helpers, VMA/mm locking, user copy, text poking sync, and `CONFIG_X86_64` / `CONFIG_IA32_EMULATION`.
- Risks: correctness is instruction-form sensitive; RIP-relative rewriting is subtle, trampoline reachability is limited to rel32 range, and patching races are handled carefully but remain high-risk code.
- Study notes: follow three phases separately: validation/analyze, pre/post XOL execution, and optimized probe replacement.
