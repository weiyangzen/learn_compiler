# Research: sources/bpf-next/rust/kernel/jump_label.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/jump_label.rs`
- Purpose: exposes static-key branching to Rust via `static_branch_unlikely!`, mapping to either `static_key_count` or arch-specific inline asm depending on `CONFIG_JUMP_LABEL`.
- Important symbols/config: `arch_static_branch!` is only built under `CONFIG_JUMP_LABEL`; it includes generated assembly from `$(OBJTREE)/rust/kernel/generated_arch_static_branch_asm.rs`; `bool_to_int` exists purely to constrain asm const arguments to real booleans.
- Dependencies/integration: tightly coupled to kernel `static_key` C definitions and generated build artifacts; this is build- and arch-sensitive plumbing rather than general application logic.
- Risks/study notes: macro use is explicitly unsafe because the key must be a real C-defined static key of the stated type/field layout; build failures are likely if the generated asm file is missing or mismatched with target config/arch.
