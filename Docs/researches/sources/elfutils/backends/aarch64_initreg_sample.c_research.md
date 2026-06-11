# Research: sources/elfutils/backends/aarch64_initreg_sample.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/aarch64_initreg_sample.c`
Purpose: populates AArch64 DWARF registers from a perf-style register sample and extracts `sp`/`pc`. `aarch64_set_initial_registers_sample()` remaps sampled registers into a fixed 33-slot DWARF array and only emits caller-scratch `x0..x18` if any scratch register was present.

Dependencies: generic sample helpers from `libebl_CPU.h`, perf register mapping supplied by the backend, and `setfunc`. Integration role: supports unwinding from sampled rather than ptraced register state.

Risks/study notes: PAC stripping is explicitly unimplemented and called out as a future issue for unwinding authenticated return addresses. FP registers are skipped entirely.
