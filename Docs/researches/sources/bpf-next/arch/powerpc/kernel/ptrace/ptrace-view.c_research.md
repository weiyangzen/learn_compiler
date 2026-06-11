# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-view.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-view.c`
Purpose: core regset/view implementation for PowerPC native and compat ptrace, including register name/offset lookup and per-feature regset tables.

Important symbols/configuration: `regoffset_table[]`, `regs_query_register_offset()`, and `regs_query_register_name()` support textual register lookup; `ptrace_get_reg()`/`ptrace_put_reg()` implement single-register access with special handling for synthetic MSR/DSCR/SOFTE semantics; `native_regsets[]` and `compat_regsets[]` define the exported ELF note/regset ABI; `task_user_regset_view()` selects native vs compat at runtime.

Dependencies/integration: central dispatcher for helpers from `ptrace-fpu.c`, `ptrace-altivec.c`, `ptrace-vsx.c`, `ptrace-spe.c`, `ptrace-tm.c`, and config-specific regsets; relies on `membuf`, `user_regset_copyin`, nospec helpers, and many thread fields.

Risks: this is ABI-heavy code. Offsets, regset indices, and special cases like `SOFTE` and AMR masking must remain stable; there is a suspicious-looking `ebb_set()` guard that returns `-ENODATA` when `used_ebb` is true, unlike the getter’s logic, worth reviewing.

Study notes: read the regset arrays as the user-visible contract. The compat half reuses many native helpers but changes GPR width/packing rules.
