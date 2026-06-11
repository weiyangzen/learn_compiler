# Research: sources/bpf-next/arch/x86/include/asm/uprobes.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/uprobes.h`
Purpose: x86 architecture definitions for uprobes instruction decoding, execute-out-of-line (XOL), and per-task saved probe state.

Important symbols/configuration: defines `uprobe_opcode_t`, instruction size limits (`MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`), software-breakpoint opcode `0xcc`, and optimization flags. `struct arch_uprobe` stores original/ixol bytes plus variant-specific decode metadata for branches, default-parameter fixups, and push instructions. `struct arch_uprobe_task` stores saved scratch/trap state.

Dependencies/integration: depends on notifier types and probe execution code elsewhere. `is_uprobe_at_func_entry()` is declared when `CONFIG_UPROBES` and stubbed otherwise.

Risks/study notes: `struct arch_uprobe` is compact and union-heavy, so consumers must respect the active decode mode. The breakpoint encoding and instruction-length fields are architecture ABI facts for probe patching.
