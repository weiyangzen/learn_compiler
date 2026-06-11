# Research: sources/bpf-next/arch/mips/kernel/fpu-probe.h

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/fpu-probe.h`
Purpose: public interface for MIPS FPU probing/setup, with compile-time stubs when floating-point support is absent.

Key symbols/configuration: under `CONFIG_MIPS_FP_SUPPORT` it declares `mips_fpu_disabled`, `__cpu_has_fpu()`, `cpu_set_fpu_opts()`, `cpu_set_nofpu_opts()`. Otherwise it replaces them with inline no-ops and hardcodes `mips_fpu_disabled`/`FPIR_IMP_NONE`.

Dependencies/integration: included by kernel code that wants a uniform FPU setup API regardless of whether FPU support is compiled in. Pulls in `asm/cpu.h` and `asm/cpu-info.h` for `cpuinfo_mips`.

Risks/study notes: the `#else` path intentionally changes semantics from runtime detection to compile-time absence; callers must tolerate stubs that silently do nothing.
