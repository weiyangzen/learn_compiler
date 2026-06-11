# Research: sources/bpf-next/arch/mips/kernel/genex.S

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/genex.S`
Purpose: low-level exception and interrupt entry code for MIPS, including generic vectors, vectored interrupts, NMI/EJTAG handlers, idle skipover logic, and auto-generated per-exception handlers.

Key symbols/configuration: `except_vec3_generic`, `except_vec3_r4000`, `handle_int`, `except_vec4`, `except_vec_vi`, `ejtag_debug_handler`, `nmi_handler`, and the `BUILD_HANDLER` macro family for `adel`, `dbe`, `fpe`, `watch`, etc. `r4k_wait` and `BUILD_SKIPOVER_PROLOGUE` cooperate with idle/wait interrupt handling.

Dependencies/integration: tied to `stackframe.h` save/restore macros, CP0 registers, IRQ tracing hooks, per-CPU IRQ stacks (`irq_stack` from `irq.c`), and higher-level C handlers like `do_*`, `plat_irq_dispatch`, `ret_from_irq`, `nmi_exception_handler`.

Risks/study notes: vector size comments are strict ABI/layout constraints. IRQ-stack switching and skipover logic must preserve unwindability and idle correctness. Assembly uses many config-dependent paths (`CONFIG_TRACE_IRQFLAGS`, `CONFIG_CPU_MICROMIPS`, `CONFIG_MIPS_FP_SUPPORT`, `CONFIG_HARDWARE_WATCHPOINTS`).
