# Research: sources/bpf-next/arch/mips/include/asm/mipsregs.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/mipsregs.h`
Purpose: central MIPS register/bitfield header. It defines CP0/CP1 register numbers, status/cause/config bit encodings, TLB/page-table constants, and the inline-asm helpers used to read/write privileged registers and issue TLB/guest-TLB operations.

Important symbols/configuration:
- `CP0_*` / `C0_*` name both assembler and C/uasm views of CP0 registers, including virtualization (`GUESTCTL*`), page-walker (`PW*`), perf, debug, watch, and vendor-specific registers.
- Large families of bit definitions: `ENTRYLO_*`, `ST0_*`, `CAUSE*`, `EXCCODE_*`, `MIPS_CONF*`, `MIPS_GCTL*`, `MIPS_WATCH*`, `MIPS_PERFCTRL*`, `FPU_CSR_*`, etc.
- Config-driven page sizing via `CONFIG_PAGE_SIZE_*` selects `PM_DEFAULT_MASK`/`PM_HUGE_MASK`.
- ISA/toolchain gating is pervasive: `CONFIG_64BIT`, `CONFIG_CPU_MICROMIPS`, `CONFIG_SYS_SUPPORTS_MIPS16`, `TOOLCHAIN_SUPPORTS_XPA`, `TOOLCHAIN_SUPPORTS_VIRT`, `TOOLCHAIN_SUPPORTS_DSP`, `TOOLCHAIN_SUPPORTS_MSA`.

Dependencies:
- Pulls in `linux/types.h`, `asm/hazards.h`, `asm/isa-rev.h`; many helpers assume hazard/barrier macros and CPU feature macros exist elsewhere.
- Uses local IRQ save/restore, CPU feature flags, and kernel thread flags without defining them here.

Integration role:
- This is the architectural ABI surface for low-level MIPS code: MMU code, exception handlers, virtualization, DSP/MSA/FPU state management, perf counters, and device/vendor code all consume these macros.
- The `read_c0_*` / `write_c0_*` / `read_gc0_*` families standardize privileged register access across 32/64-bit and guest/root contexts.
- `__BUILD_SET_C0` / `__BUILD_SET_GC0` generate common bit-twiddling helpers such as `set_c0_status()` and `clear_c0_config5()` used by higher-level code.

Risks:
- Heavy inline assembly with ISA-mode switching and toolchain fallbacks is easy to break across assemblers or CPU revisions.
- 32-bit kernels accessing 64-bit CP0 state rely on split read/write paths with IRQ disabling; correctness depends on hazard ordering.
- Many bitfields overlap by CPU family; misuse on the wrong core can silently program the wrong semantics.

Study notes:
- Read this in layers: register numbering, status/cause/config bitfields, raw access macros, then higher-level helpers (`tlb_*`, guest TLB ops, DSP/MSA helpers).
- The guest CP0 and XPA/virt fallback macros are especially important for understanding how the tree tolerates older toolchains.
